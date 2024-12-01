# Updated ideas

The final protocol is derived from the advice I was given during the last review meeting.
In particular, the ideas was to treat register and memory writes as normal variables (because, in essence, this is what
these operations represent).

The implementation of this idea is, thus, the following:

We would like to keep track of the contextual state of the processors memory, e.g. know what is currently
in which register, and what is currently in each memory location (for starters we are only concerned with a stack).

For this we define two maps, one for register monitoring, and another one for stack monitoring. 
All the variable declarations, are always memory writes. Hence, whenever a variable is declared,
we record this into a memory map. In particular, we use the effective address of the variable as a key,
and the structure containing the contents of the variable, i.e. data type, and its numerical value as a map value.

Without loss of generality, we also say that any register write has to be resolvable to a non-empty memory read.
I.e., it is safe to say that when a write to register is accompanied with a read from memory, the entry with
this memory address would already exist in the memory table.
