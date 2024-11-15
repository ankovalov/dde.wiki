# Clarity at last

In order to extract the desired graph, we will first scan for anything
that can be considered a valid transformation rule for variables, i.e.
operations like MUL, DIV, ADD and SUB. However, on top of that we will also
add a set of routine names that will be differentiated with correspolnding conjugate
routines, i.e. sin with cos. We do not want to attempt the differentiation
of the implementation of these routines.

Hence, the first step is to scan for possible transformation rules for
variables. It is important to filter out those instructions that do use
transformation rules, but are not applied to operands that can be classified
as variables, e.g. computing an address for a stack pointer etc.

It is, therefore, useful to clarify what "a variable" means in this context.
A variable is any value that has its origin in memory. Yet, if an operation
is carried out on values in registers as operands alone, it is too early to discard
it as not a transformation. We should backtrace a couple operations to see if load
from memory could have occured.

Next, for node construction, it is important to keep track of all occured variables
via their memory locations.

- NOTE: Is there a problem in differentiating between stack based and heap based variables?
- Can there be data loss associated with this difference?
