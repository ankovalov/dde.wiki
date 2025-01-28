# Post-meeting reflections

The outline of further steps:

1. Develope a robust differentiation tool for dfp binary ops.
2. Add support for a subset of functions invoked via 'call' instruction.
3. Write a simple demo with the Newton method. Use the presented idea, i.e. instrument down the stack from some target symbol.
4. Store both parents and children nodes. This is useful for tangent mode, and desirable not to do graph inversion explicitely.
5. Present the demo.
6. Benchmarks accuracy vs time. Proper AD tool vs FD vs DDE.
7. Proceed to code documentation + README + thesis.
7. (\*) Provide and outlook on how this project could be advanced further. i.e. keep track of vector instructions, add single precision fps and int... how a graph could
be optimized from the perspective of using code blocks as direct transformations.


## Finalization of FP BOPS

Subtraction and division are still not supported. I am also not sure if bitshifting magic can happen with fps.


## Testing of the library

Clean up testing, i.e. link against generated objects, or at least re-use the sources.


## Call dictionary

Provide a dictionary of signitures for mathematical functions that we wish to treat directly.
Add corresponding instrumentation and analysis logic for them.


## Newton demo

The only unclear bussiness for me is how should I access pin tool runtime objects from target program runtime.


## Result preparation

The goal would be to run the same set of programs with derivative evaluation using e.g. dco++ (although this is not really a competitor for us),
finite differences and our dde tool.

The metric we would like to juxtopose is speed and numerical error. Also, FD does not really let you do adjoint XD
We might even be faster.

**NOTE:**

We might be faster than FD due to the fact that FD does not allow for adjoints.
