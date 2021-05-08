# Motivation
Proper tail calls were implemented using two approaches: [return_call instructions](https://github.com/WebAssembly/tail-call) (supported only by Chrome as of 22/04/2021) and compile-time transformations aka trampolining (currently supported by most browsers - Chrome, Safari, Firefox - and NodeJS).

The approach followed by the `return_call` spec requires the browsers to operate on the managed stack to replace the stack frame of the caller with the frame of the callee. This approach in theory is more efficient, has a lower latency and can allow the abstractions in Source to be closer to the abstractions in the compiled WebAssembly. Hence, it is more maintainable and allows you to introduce more features with fewer corner cases.

However, to deal with the lack of browser support and support the Source 1 spec with tail calls, trampolining was introduced which relies on compile-time transformations and deferred operations. There is added latency due to introduced transformations and deferred operations but the difference appears to be negligible in practice. A glaring issue is the maintainability as new features will have to adhere to unconventional functional semantics and function application conventions. The implementation is similar to [SICP 5.5](https://source-academy.github.io/sicp/chapters/5.5.3.html).

# Identifying tail calls
Tail calls were identified in the IR layer of sourceror where the `ExprKind` of function applications are `Appl` and `DirectAppl`. The reason the identification was performed in the IR and not the backend was to allow future optimizations to make use of this information to make decisions.

The technique used to identify tail calls, aka hitchhiking, involves passing the value of `bool(is_tail)` along with the functions involved in the Depth First Search when parsing `es_program` nodes to produce an `ir_program`.

```rust
fn post_parse_expr(
    es_expr: Node,
    parse_ctx: &mut ParseState,
    depth: usize,
    num_locals: usize, // current number of IR locals
    filename: Option<&str>,
    ir_program: &mut ir::Program,
    is_tail: &bool,
) -> Result<ir::Expr, CompileMessage<ParseProgramError>> {
...
}
...

fn post_parse_return_statement
...
    let result = ir::Expr {
        vartype: None, // return statements produce Void
        kind: ir::ExprKind::Return {
            expr: Box::new(post_parse_expr(
                          *es_return.argument.unwrap(),
                          parse_ctx,
                          depth,
                          num_locals,
                          filename,
                          ir_program,
                          &true,
                          )?),
        },
    };
    return Ok(result);
...
```
When parsing the inner expression of a return statement, the value true is supplied to `post_parse_expr` which hitchhikes the information. `is_tail` is significant to two types of expressions, call expressions and conditional expressions.
```rust
...
fn post_parse_expr(
...
    NodeKind::CallExpression(call_expr) => post_parse_call_expr(
            call_expr,
            es_expr.loc,
            parse_ctx,
            depth,
            num_locals,
            filename,
            ir_program,
            is_tail,
        ),
...
        NodeKind::ConditionalExpression(cond_expr) => post_parse_cond_expr(
            is_tail,
            cond_expr,
            es_expr.loc,
            parse_ctx,
            depth,
            num_locals,
            filename,
            ir_program,
        ),
...
}
```
Primitive operations and declarations implicitly parse the value false when parsing inner expressions. In doing so, scenarios like below are implicitly flagged as not tail calls which inductively extends to conditional expressions as well.
```javascript
function f() {
    return g() + 1;
}
```

The end result are the following IR `Expr`. The backend can use the `is_tail` flag to transform applications.
```rust
    Appl {
        func: Box<Expr>,
        args: Box<[Expr]>,
        location: SourceLocation,
        is_tail: bool,
    },

    DirectAppl {
        funcidx: FuncIdx,
        args: Box<[Expr]>,
        is_tail: bool,
    }, 

```

With the above implementation, tail calls will be identified in the following situations:
|Regular return calls | Conditional return calls|
---|---
|```function f() { return g(); }```|```function f(n) {  return n ? g() : 1 }```| 

# Trampoline Specifications
The general idea is to completely execute a function and indicate that no tail calls were performed or defer the function execution, store signature of the tail callee, return from the caller and then run the tail callee.

Trampolining transforms the functions from the Source 1 semantics (same as notes_8) to the following simplified semantics for WebAssembly
|Semantic Domain | Definition | Explanation|
---|---|---
|Func | `DV * DV .. DV -> Bool` | Functions always return `bool(is_tail)`|
|Appl | `DV * DV .. DV * Func -> IR_Result` | Applying a function with tail calling convention to get final result|
|IR_result | `Any` | Matches JS values. Any is used to allow types to be propogated to JS|

Since functions always return `Bool` how do does an `Appl` apply a function to get the final result. One solution would be to use multi-value returns and return the result along with the `Bool` when no tail-calls are performed. This is has two major issues: multi-value returns are an experimental feature and WebAssembly does not allow function signature to change at runtime depending on tail call.

The approach chosen is to use the [linear memory unprotected stack](https://github.com/source-academy/sourceror/wiki/Backend) to store the value of the result or the function details of the tail callee to call after the return. The runtime decision will be based on the returned `Bool`.

## Auxiliary Trampoline Function
The auxiliary trampoline function takes in the function and its arguments, and applies the functions to get the end result. It provides a simplified abstraction to the tail calling convention enabling the `Appl` semantic domain in WebAssembly. The underlying implementation of the trampoline, however, is not a function but instead a WebAssembly loop that keeps executing until the `Bool` returned by a function is false followed by fetching the result from the unprotected stack(linear memory).

# Implemenation
The implementation of the trampoline revolves around changing the following conventions in the backend. Please refer to the code comments for a detailed explanation and in-depth changes to the wasm stack.

## Return convention (function declaration - `func.rs`)
``` rust
        ir::ExprKind::Return { expr: inner_expr } => {
            // For return expressions, we assume that any type inference engine already ensures that:
            // - the return type of this function is not Void
            // - the inner expr type is not Void
            // - the return type is at least as wide as the inner expr type
            match inner_expr.vartype {
                None => panic!("ICE: IR->Wasm: expression in return statement cannot be Void"),
                Some(inner_type) => {
                    match ctx.return_type {
                        None => panic!("ICE: IR->Wasm: cannot have return expression in a function that returns Void"),
                        Some(ret_type) => {
                            // net wasm stack: [] -> [<expr.vartype>]
                            encode_expr(inner_expr, ctx, mutctx, 
                            {
                                // net wasm stack: [inner_type] -> []
                                encode_result_return_calling_conv(
                                    inner_type,
                                    ctx.stackptr,
                                    mutctx.scratch_mut(),
                                    expr_builder,
                                );
                                // net wasm stack: [] -> [i32(is_tail == 0)]
                                expr_builder.i32_const(0);
                            }
                            expr_builder.return_();
                        }
                    }
                }
            }

```
The primary change over here is that after encoding the inner expression of the return, the return value is converted to type `Any` and always stored on the unprotected stack for the trampoline to retrieve. The assumption here is that an early return will happen in case of a tail call preventing the return convention.

## Encode tail call (function declaration - `func.rs`)
When a tail `Appl` `Expr` is identified, the function details of the tail call are stored on the unprotected stack, 1 is pushed on the operand stack in WebAssembly and an early return is triggered. Hence, caller returns `is_tail = true`.
```rust
                encode_tail_appl(
                    expr.vartype,
                    func,
                    args,
                    location,
                    ctx,
                    mutctx,
                    expr_builder,
                );
                // Early return
                expr_builder.return_();
```
## Application convention (function application - `func.rs`)
An indirect call to the caller is executed followed by triggering the trampoline.
```rust
fn encode_trampoline<H: HeapManager>(
    return_type: Option<ir::VarType>,
    ctx: EncodeContext<H>,
    mutctx: &mut MutContext,
    expr_builder: &mut wasmgen::ExprBuilder,
) {
    // If [i32(is_tail == 1)] run tail_calling conv again. If [i32(is_tail == 0)]
    // then run post_appl_calling_conv already as no further tail calls.
    mutctx.with_unused_landing(|mutctx| {
        multi_value_polyfill::if_(
            encode_opt_vartype(return_type),
            ctx.options.wasm_multi_value,
            mutctx,
            expr_builder,
            |mutctx, expr_builder| {
                // net wasm stack: [i32(is_tail == 1)] -> [i32(is_tail == 1)] or
                // net wasm stack: [i32(is_tail == 1)] -> [i32(is_tail === 0)]
                encode_tail_calling_conv(ctx, mutctx, expr_builder);
                expr_builder.if_(&[]);
                {
                    // Keep looping until the i32 value on the stack is 0.
                    expr_builder.loop_(&[]);
                    {
                        encode_tail_calling_conv(ctx, mutctx, expr_builder);
                        expr_builder.br_if(0);
                    }
                    expr_builder.end();
                }
                expr_builder.end();

                // Now that no other tail calls need to be run, we can retreive
                // the result from the unprotected stack.

                // net wasm stack: [] -> [ir_return_type]
                encode_post_appl_calling_conv(
                    Some(ir::VarType::Any),
                    ctx.options.wasm_multi_value,
                    ctx.stackptr,
                    mutctx.scratch_mut(),
                    expr_builder,
                );
            },
            |mutctx, expr_builder| {
                // net wasm stack: [] -> [ir_return_type]
                encode_post_appl_calling_conv(
                    Some(ir::VarType::Any),
                    ctx.options.wasm_multi_value,
                    ctx.stackptr,
                    mutctx.scratch_mut(),
                    expr_builder,
                );
            },
        );
    });
}

```
The trampoline is a finite state machine implemented using loops. If the caller returned 1 (`is_tail = true`) the trampoline retrieves the tail call details and arguments from the unprotected stack and recursively executes the tail calls until the last function returns a 0 (`is_tail = 0`). The trampoline then retrieves the final result from the unprotected stack and exits.

## FFI Imported Function Wrapper
FFI functions imported from javascript do not follow the trampoline calling convention. Hence, a wrapper function needs to be created for each imported function that adapts the imported functions to the trampoline calling convention.
```rust
// Call imported ffi functions directly and store result on the unprotected stack.
// Allows imported functions to follow the trampoline calling convention with thunks.
// The wrapper function is called instead of the imported function.
pub fn wrap_import(
    imported_func: &wasmgen::ImportedFunc,
    result_type: &ir::VarType,
    wasm_module: &mut wasmgen::WasmModule,
    stackptr: wasmgen::GlobalIdx,
) -> wasmgen::FuncIdx {
    // register the wrapper function to ge the local function id
    let (_, wasm_funcidx) = wasm_module.register_func(&imported_func.func_type);

    // Code for the wrapper function
    let mut code_builder = wasmgen::CodeBuilder::new(imported_func.func_type.clone());
    {
        let (locals_builder, expr_builder) = code_builder.split();
        let mut scratch: Scratch = Scratch::new(locals_builder);

        // net wasm stack: [] -> [<num_args>]
        for (i, _) in imported_func
            .func_type
            .param_types
            .iter()
            .copied()
            .enumerate()
        {
            expr_builder.local_get(wasmgen::LocalIdx { idx: i as u32 });
        }

        // call the real imported function
        expr_builder.call(imported_func.func_idx);

        // Store the result of the function call on the unprotected stack with type any.
        // net wasm stack: [<result_type>] -> []
        encode_result_return_calling_conv(*result_type, stackptr, &mut scratch, expr_builder);

        // net wasm stack: [] -> [i32(is_tail = 0)]
        expr_builder.i32_const(0);
        expr_builder.return_();

        expr_builder.end();
    }
    // commit the wrapper function function
    wasm_module.commit_func(wasm_funcidx, code_builder);

    wasm_funcidx
}
```
The the wrap_import function calls the imported function directly and stores the result onto the unprotected stack and returns `i32(is_tail = 0)`. Application of imported functions always calls the wrapper.

# Changelog
1. `return_call` and trampoline shim to allow future browser support.
2. Identification of undefined return to bypass trampoline.
3. Adding `is_tail_callable` to `ir::Func` to prevent primitive functions from having wrong function signature in `encode_funcs`.
4. Adding `is_import` in `OverloadEntry` to identify if an overload was imported or not to bypass the trampoline.
5. thunks always return bool and hence no need to performing widening and restoring since result is already stored on unprotected stack.
6. encoded arguments for indirect call store the arguments at an offset of 5 to allow tail calls to store function details.