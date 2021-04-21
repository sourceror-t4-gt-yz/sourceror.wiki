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
```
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

# adf 