# General concept

<details>
  <summary>TLDR</summary>

1. Pin's instrumentation model, i.e. its JIT approach.
2. Prerequisites to build a DAG (starting with its simplest form).
3. Implementation approach based on 3 primary stages.
4. Extend use cases with grammars.

</details>


## Instrumentation model

A program, can be represented as an ordered set of instructions:

```
I = {i0, ... in}.
```

The execution of this set is not strictly sequential, though. Some instructions
have an effect of jumping to an arbitrary place within the set, thereby disturbing
the sequential execution.

The programs, nevertheless can be grouped into basic blocks, that contain only sequential
instructions (anything before a branch). Hence, the following transformation of a program is also valid

```
I = {i0, ..., in} -> {bbl0, ..., bblk}, where k < n.
```

Within the Pin runtime, each basic block is intercepted for instrumentation before the first execution, and happens **only once**.
This is then followed by a potential transofrmation of the basic block, and the resultant program
is what gets submitted to the CPU. Effect of Pin on the original program is thus as follows:

```
I -> | PIN | -> J = {j0, ..., jm}.
```


<details>
  <summary>Example</summary>

```c

// foo encapsulates a basic block
void foo() {
  int x = 3, y = 4;
  int z = x * y;

  return;
}

int main() {
  /*
  * The first encounter of foo bbl. This will trigger an instrumentation,
  * within which we can change the original form of the bbl, as well as access context specific data,
  * e.g. which registers are used or what is the memory access pattern.
  */
  foo();

  foo(); // The 2nd encounter of foo bbl. This will not trigger instrumentation anymore. Because the code has already been potentially changed.
  foo(); // The 3d encounter of foo bbl. This will not trigger instrumentation anymore. Because the code has already been potentially changed.

  return 0;
}
```
</details>


## DAG

Information available during the instrumentation should be sufficient to construct a DAG, which represents an execution of a program at hand.
Specifically, we need:

1. Nodes, which correspond to variables. Nodes are of two types:
  - Either declared
  - Or represent the result of the computation, which brings us to (2)
2. Identification of a computation process, also called *transformation*.

Hence to construct a DAG we need to identify what are nodes in our instrumented program, and what are transformations.

**Nodes** (aka variables) are formally defined as any values that (eventually?) trace its origins to memory

<details>
  <summary>Example</summary>

Denoised assembly of a potential basic block (actually corresponds to `foo` function shown before):

```
...
movl   $0x4,-0x4(%rbp) // Declare int with value 4
movl   $0x3,-0x8(%rbp) // Declare int with value 3
mov    -0x8(%rbp),%eax // Move 2nd declaration to register eax preparing it for the OP
imul   -0x4(%rbp),%eax // Use direct stack access for the 1st operand, and eax for the 2nd
mov    %eax,-0xc(%rbp) // Store the result onto stack
...
```

As can be seen from above `imul` alone does not contain all the neccessary information to construct
a graph, which would correspond to this transofrmation. We need to look back to search for the origins
of value in %eax during the transformation; moreover, we need to look ahead to search for the destination
of the result of the computatin.

Hence, we look to create a structure that would have the form akin to the following:

```text
{
  "operands" : [-0x4(%rbp), -0x8(%rbp)]
  "result" : [-0xc(%rbp)],
  "transformation" : "*"
}
```

Where values like `-0x4(%rbp)` represent effective addresses, and would serve as unique identifiers of
variables.


### Nuances

Effective addresses for the stack based variables for the same basic block, could potentially
be the same...
</details>

**Transformations** are pretty self explanatory. Candidates are:

1. Binary operations
2. Call instructions
3. ...


## Summary

We, thus, can identify 3 primary stages, which should be executed during the instrumentation process
to grant sufficient information to construct a DAG:

1. Identification of a transformation candidate
2. Variable recovery - resolve values in registers to memory locations by looking back (or other means)
3. Result recovery - resolve register which stores the result to the final destination in memory

<details>
  <summary>Example</summary>

```
...
movl   $0x4,-0x4(%rbp) // Declare int with value 4
movl   $0x3,-0x8(%rbp) // Declare int with value 3
mov    -0x8(%rbp),%eax // Move 2nd declaration to register eax preparing it for the OP
imul   -0x4(%rbp),%eax // Use direct stack access for the 1st operand, and eax for the 2nd
mov    %eax,-0xc(%rbp) // Store the result onto stack
...
```
</details>


## Identification grammars for extensibility

We can define use cases of, e.g. what a transformation is, and what type of variable we are dealing
with and thus the strategy on how to recover it using grammars.


```text
Stack-based integer binary operation

Transformation ::= Operation Operand Operand
Operation ::= 'ADD' | 'IMUL' | 'SUB'
Operand ::= Immediate | Register | Memory
Memory ::= create new node or extract from node buffer
Register ::= resolve to memory -> Memory
Immediate ::= process somehow
```

We could then describe an appropriate scenario for handling floating points or calls to higher level
routines like trig functions etc.


## PS

<details>
  <summary>Surprise</summary>

I found it peculiar how compiler translated integer multiplication by 6 (this led me to think
about modular approach with grammars):

```c

int main() {
  int x = 4;
  int y = 6 * x;

  return 0;
}
```

See if you can decode it =)

```
movl   $0x4,-0x4(%rbp)
mov    -0x4(%rbp),%edx
mov    %edx,%eax
add    %eax,%eax
add    %edx,%eax
add    %eax,%eax
mov    %eax,-0x8(%rbp)
```

</details>
