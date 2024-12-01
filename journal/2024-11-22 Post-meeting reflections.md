# Post-meeting reflections

During the meeting I was proposed to use a register as a variable.
And this might actually be a good idea. The question is only, how do
I utilize this during Pin's instrumentation stage?

I could essentially keep track of all the register read from memory operations as the instrumentation process advances,
and when a transformation candidate is encountered I could check it against the grammar, and
if it passes - provide all the neccessary context for its execution.


## Stack address identifier

This is actually quite a dangerous bussiness, since the stack frames for the same function called in different times
might collide. This will induce a scenario during which a temporary variable will correspond to the same graph node,
first and foremost it is inaccurate, but secondly does it matter? Question is, can it be such that this variable acquires
different values during different calls? Absolutely!

So essentially how do I perform variable identification then?


## What to keep and what to ignore?

It is clear that there are nodes that I might not be interested in including into the computational graph, due to their nature,
i.e. auxilary computation variables.

Essentially, in this section I am trying to argue against using the memory location as an identifier, due to its non-uniqueness (as
discussed above). Stack allocated variables can be placed in the same slot, although, their nodes should be different.

What operations can be done to a variable?

1. Definition
2. Transofrmation
3. Overriding

What is the difference betweem (2) and (3)? The difference is that in (2) the context should somehow be
preserved, while in (3) it gets lost.


## Reconciliation

I will start with a simplified heuristic - every variable that is defined in main will be suspected of being a DAG node.
Some of those variables might, of course, be base level auxilary variables.
