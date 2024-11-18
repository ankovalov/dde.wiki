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
  * e.g. which used regs are used or what is the memory access pattern.
  */
  foo();

  foo(); // The 2nd encounter of foo bbl. This will not trigger instrumentation anymore. Because the code has already been potentially changed.
  foo(); // The 3d encounter of foo bbl. This will not trigger instrumentation anymore. Because the code has already been potentially changed.

  return 0;
}
```
</details>
