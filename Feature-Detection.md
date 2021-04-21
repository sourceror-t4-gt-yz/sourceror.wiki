# Motivation
Browser feature support in WebAssembly is limited with some browsers not supporting WebAssembly altogether. In order to work with experimental features, identify requirements, standardize an environment for development and provide compile flags, a feature detection web application was required. Instead of using `wasm-feature-detect`, `wasm-check` was used since it checks for more updated opcode compatibility and can consumed without compatibility errors with the `sourceror-driver` and `e2e` ecosystem.

# Idea
The idea behind feature detection is to use the Javascript WebAssembly API, specifically the validate routine, to pass typed wasm binary with feature specific opcode and catch exceptions to identify compatibility.

The current list of features supported:

1. bigInt
2. bulk
3. exceptions
4. mutableGlobal
5. multiValue
6. saturateConversions
7. signExtensions
8. tailCall
9. threads
10. simd
11. references
12. typeReflection
13. funcReferences

The Javascript WebAssembly attempts to compile the binary to a Module. If the binary compiles, the feature is compatible. If it fails, an exception is thrown which can be caught indicating incompatibility with the browser. For example, Firefox does not support opcode `13`: return_call. Hence, when compiling the WebAssembly binary code to a Module Object, the tailCall feature will checked as incompatible.

`wasm-check` provides context into the WebAssembly compilation process. The WebAssembly creators themselves call it an Abstract Syntax Tree. The binary can be converted into a module Object that can be interpreted by the browser in a separate process natively adding a performance advantage.