# 2024-11-12


## Pin instrumentation approach

In this section I touch on Pin instrumentation approach. Pin essentially has
two most important stages.

1. JIT-based instrumentation
2. Analysis

In a nutshell, (1) step executes on the granularity of traces. These are pretty much like
basic blocks - sequential segments of code, which compiler groups for analysis.
Pin, also groups such segments for instrumentation. In particular, it uses traces
to inject instructions that return the control flow back to the pin for further instrumentation.

It, however, does it in a JIT-compilation manner. E.g. imagine a set of original instructions
that comprise a trace, i.e. I = {i0, ..., in}.

What pin does is extends the set I with prepending instruction RTP - return to Pin, and
postpending instruction of the same type, hence the new set I* = {RTP} + I + {RTP} = {RTP, i0, ..., in, RTP}.

When the prepending RTP is encountered, Pin recieves the control, and does the neccesaary override of the I (if provided by
user). This transforms I -> J, where J is similar to I, ins a sense that J / I != {}, or it can be a complete
override of I, such that J / I == {}. After that Pin removes prepending RTP instruction, since this trace was
instrumented, and for the sake of performance will not be interrupted anymore, hence the final set of instructions
submitted to the processor is J* = J + {RTN}, where postpending RTN is neccessary to capture the next trace block.

The postpending RTN of the current trace is the prepending RTN of the next trace.


## Assembly syntax

Let's quickly look at the mov instruction - "mov src, dest".

In this case src and destination can be literal value, value in register, or value in memory referenced by the
address in register.

1. Litteral value, i.e. 0x3
2. %rax
3. (%rax)


## Learning about memory and registers access

It is useful to understand the full IO patter of a particular instruction. This is precisely, what Pin allows for.
Each instruction can have a set of registers it reads from and writes to. Often times a reg IO is combined
with a correspondig mem IO, i.e. when a memory address is loaded into the register for further processing.


## Graph extraction

We could use the above knowledge to traverse a set of instructions. When an operation, which corresponds to a mapping
is encountered, we try to analyze, which IO pattern it exhibits. If from the context it is not immediately obvious, which
variable is used, i.e. if register is referenced, but with already loaded value into it, we need to backtrace to
understand where this value came from into the register. This will probably be the strategy.
