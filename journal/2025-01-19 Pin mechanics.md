# 2025-01-19

Although Pin's mechanics was already partially discussed in my previous journal entries, I would like to dedicate
another disucssion to solidify the ideas used.

In particular I would like to talk about traces and basic blocks. As stated in Pin's User Guide document, Pin
starts its instrumentation process from the beginning of the program or more generally from the beginnig of the
branch target (head of the branch target), for example if there is such a sequence of instructions:

```text
  branch to a

a:
  ins 1
  ins 2
  ...
```

Then the "branch to a" instruction would be the end of the previous trace, and "ins 1" would be the beginning of the new trace.
Each trace is further devided into basic block sections, where each basic block is separated by a conditional branch.

However, there is a possibility for traces to be reinitialized if a branch from within the trace is taken outside of the trace's scope.
This effectively causes trace's contents to be recomputed. It can happen that an instruction from the current trace points to an instruction located
couple of positions above, which would cause the new trace to be almost identical to the current one content-wise except for the inclusion of 2 new
instructions. It is important to be aware of such a behaviour in order not to perform certain computations about an instruction multiple times.
