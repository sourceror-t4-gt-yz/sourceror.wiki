# Motivation
Browser feature support in WebAssembly is limited with some browsers not supporting WebAssembly altogether. In order to work with experimental features, identify requirements, standardize an environment for development and provide compile flags, a feature detection web application was required. Instead of using `wasm-feature-detect`, `wasm-check` was used since it checks for more updated opcode compatibility and can consumed without compatibility errors with the `sourceror-driver` and `e2e` ecosystem.

# Implementation
The idea behind feature detection is to use the Javascript WebAssembly API, specifically the validate routine, to pass typed wasm binary with feature specific opcode and catch exceptions to identify compatibility.

The current list of features supported:
1. 