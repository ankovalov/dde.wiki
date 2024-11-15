# 2024-10-05

It might be worthwhile starting with instrumentation of some extremely basic FASM programs, e.g., a multiplication of 2 numbers.
Using assembly directly will let me work on pieces of code that are not soiled with C runtime boilerplate and will provide a clean
access to only the desired instructions.

## Concerns

During instrumentation it might be chellanging to extract all the information needed for a differentiation engine from a single
instruction. Therefore, there might be a need to search for some appropriate differentiation relevant context.
By this I mean a situation, when just the information present on the instruction level granularity is not sufficient for the use case of
an AD engine. For instance, a `mul` operation operates on 2 values stored in some registers. For AD to be of any use
those values must exist within a context of a certain memory address, for example, corresponding to an input argument. It will, therefore,
be required to trace down the origin of values placed in those registers to assess the relevance of the operands for the AD, and if such
relevance is establshed compute derivatives appropriately.

The question also is, how do we make instrumentation context aware, i.e., what if we want to compute derivatives only for a specific set
of variables, and we do not want to augment every computation that is happening during the run time of the program. In some sense this is
a process of filtering or ignoring unneccessary computation.
