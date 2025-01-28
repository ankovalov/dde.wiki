# 2025-01-07


## Recap

1. Understand the mechanics of Intel Pin + setup working environment
2. Get acquainted with assembly in general, and particularly with x86 assembly
3. Understand the way FPU stack works, and all the intricacies around it.
4. Write an MVP based on the register and memory hash maps


## Way forward

1. Finalize all the FP binary instructions
  - Sign change
2. Implement a call to trig functions, as a transformation
3. Write an MVP of the use case for the tool
4. Start gathering data from benchmarks, writing docs and a report


## Benchmarks

1. Identify (dis)advantageous regimes of operations. Where can dde outperform tools based on other AD approaches, i.e. by overloading?
2. Will it be possible to refactor the tool such that support for other (unimplemented) transformations can be easily added?
