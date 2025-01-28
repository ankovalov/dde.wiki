# Updates

- Tool enhancement:
  - Support for {+, \*} + {-, /, ~} = all FP binary operations
  - ABI for conditional instrumentation
  - ABI for variable marking
  - Handle compiler ABI for parameter passing to functions
- Newton's method demo on finding roots of the 4th order polynomial.


## Tool enhancement

<details>
  <summary>**BOPS**</summary>

As of now the tool keeps track only of {+, \*, -, /, ~}.
It is, of course, a limited subset, but interesting enough. Such restriction, however, allowed
to focus on other aspects of the tool development, which would be common for any set of defined
operations.

</details>

<details>
  <summary>**Tracking mechanics and extension of the op set**</summary>

1. Whenever an instruction of interest is encoutered we use it's context to extract information
useful for the graph, e.g.

```text
// Preceding instructions to build the context
fmulp -0x8(%rax)  // st(0) * -0x8(%rax) -> -0x8(%rax)
```

2. By analogy we would track calls to routines of interest, e.g.

```text
// Preceding instructions to build the context, i.e. parameter passing ABI
call @sin
```

</details>

<details>
  <summary>**ABI for Pin tool**</summary>

We define our own ABI to communicate something from the instrumented program to the instrumenting
program (pin tool).

1. Conditional instrumentation

```text
DDE_START

// Region within which pin does instrumentation.
// The rest of the program should be ignored.

DDE_END
```

2. Varible marking

```text
DDE_VAR("x", double x = 3.0)   // Force Pin tool to use "x" as a marker of the node in the graph
DDE_OUTPU("y", double y = 0.0) // -||- + disables overwrites
y = f(x);
```

3. Graph dumping
```text
// Pin instrumentation block 
DDE_GRAPH_DUMP
// Here graph should be available in a serialized form in a configured file.
```
</details>


## Newton demo

...live demo


## What's next?

- Software dev nuances:
  - Remove hardcoded things, e.g. graph path.
  - Write tests + documentaiton.
  - How to crash?
- Identify what causes the initial time spike?
- Begin writing the report.
