# 2024-10-17

At this point in time, I managed to obtain routine sybmbol names, this could conveniently be used 
to define derivative complements of computations described by those symbols.


## Argument extraction

It is generally possibile to instrument on the routine level, which is convenient for certain complex
routines, which come from standard libraries or maybe some high performance computing libraries.

In such cases, a complementaary table of routines that represent derivative computation is neccesary.
Argument value is of crucial importance.

For some reason there is a bit of complication when working with floating points.
Integer arguments, however, are detected well.

The reason for this seems to be due to the fact that floating point arguments are placed
into specific registers, that are not always used in a straightforward way. This is why Pin
does not provide a direct access to FP arguments, but rather allows user to control the access
to all the FP relevant registers manually.

Hence, my goal would be to understand how to search through those registers for meaningful values.


## FP argument extraction

...


## Identifcation of input and output vectors. Memory and operand tracing

Since we construct a computational graph, what we need is to only indentify the
roots of the graph, which will correspond to the potential input vector, as well as
outer leaves of the graph, which will correspond to the output values.

At this moment in time this can be achieved by manual specification for which variables
are inputs, and which are outputs.


## Call instruction identification

How to identify a call instruction type? And how to find what symbol it jumps to?
This is possible to achieve by first ensuring that the instruction is of type `call`.

Then during the instrumentation time an argument is passed to the instrumentation callback,
which holds the value of the branch address, this address is further used to search for the
routine, whose symbol points to that address.

This way the routine symbols can be extracted for further use in the construction of the control
flow graph.
