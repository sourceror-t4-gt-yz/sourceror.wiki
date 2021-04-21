# Motivation
There is no system test framework for Sourceror which limits development and makes feature integration harder. The obvious choice was to add the system test framework to the `sourceror-driver`. However, due to integration limitations between typescript, browser compatible test frameworks and js-slang, the end to end testing framework was written from scratch using wasm-pack for compiling the sourceror compiler to wasm. Browser support was added to allow test cases to use the browser experimental features and not be shackled by the limitations of node's WebAssembly support. js-slang was decoupled from the framework due to parser limitations and inconvenience of testing features across different chapters concurrently. 
A custom test environment was added to create on the fly test cases without having to added them to the test suites.
End to end hot reloading was added to trigger the reload when change happens in the source-compiler or the system test framework provide a better development experience. WebAssembly compile errors are printed for a granular development experience.

# Setup (root: `./e2e`)
1. Install: `npm install`
2. Start server: `npm run start`

To run all test suites, point client to `http://localhost:8080/test`. View results in the console. All test suites can be found in the `js/tests` folder. New tests suites with the format can be created and the launched test suites can be updated by apending the testSuites variable in `js/harness.js`.

To run on the fly test cases, point client to `http://localhost:8080`. View results in the console. The test case can be changed by updating the string, `code`, inside `js/index.js`. The client will live-reload to show updated results.

# Underlying concept
The underlying concept of the framework is the same as that of sourceror-driver. To use wasm-pack to compile the sourceror compiler itself to WebAssembly and execute in the browser or node by passing it an AST.
![](https://i.imgur.com/JSsAcx3.png)

# wasbindgen
A one to one map can be generated between a rust function and a WASM function that can be imported directly in javascript. This semantic feature allows use to use the sourceror library functions with very little latency.

# Syntactic Parser
Acorn is used to parse both imports and original code instead of js-slang. Acorn generates an AST that can be used directly by the sourceror compiler as a json string to compile to WebAssembly binary code.

# Import fetching
A fetch callback is provided to allow source external libraries hosted externally to be fetched and cached. These files can also be parsed and compiled.

# Result decoding
The sourceror compiler returns a tag and stores the result of the program in linear memory. The tag allows type identification to help load the result from the linear memory. A `TextDecoder` is used to help decode string retrived as `UintArray` from the string pool.

# Error functions
JS error functions are exported directly to be imported by the compiled WASM binary. This allows us to keep track of error context during runtime and compile time.

# Runtime error codes
Sourceror provides error codes to identify common errors in the run time. These codes can be decoded to get useful debug outputs.

# FFI Imports
Certain math functions like `Math.sin` can be imported by the sourceror compiled WebAssembly when importing ffi files and source files.

# Transcoder
The transcoder hellps encode and decode strings as well as other string memory operations.

# Interface
The interface combines the sourceror javascript utility functions discussed above and provides an interface to the test harness to run test cases.

# Test suite
```javascript
export default {
  name: "Functions",
  testCases: [{
    code: `
    function ok(n) {
      return n;
    }
    ok(1);
    `,
    expect: `1`
  }]
};
```
Test suites are test objects exported by the files in the `e2e/js/tests` folder. Each suite has a `testCases` attribute that has an array of test cases, each test case being an object with the `code` and `expect` attribute.

# Harness
The harness runs test suites and custom tests cases. The `testSuites` attribute in the Harness class can be changed to add new test suites. In order to run all test suites, the `start` function is run where as the `runCode` can be used to run a custom test case.  