# Polynom

```
0000000000001129 <main>:
    1129:	55                   	push   %rbp
    112a:	48 89 e5             	mov    %rsp,%rbp
    112d:	c7 45 fc 04 00 00 00 	movl   $0x4,-0x4(%rbp)
    1134:	c7 45 f8 03 00 00 00 	movl   $0x3,-0x8(%rbp)
    113b:	8b 45 f8             	mov    -0x8(%rbp),%eax
    113e:	0f af 45 fc          	imul   -0x4(%rbp),%eax
    1142:	89 45 f4             	mov    %eax,-0xc(%rbp)
    1145:	b8 00 00 00 00       	mov    $0x0,%eax
    114a:	5d                   	pop    %rbp
    114b:	c3                   	ret
```

The goal is to work with this program segment. It is particularly interesting to achieve the following
tasks:

1. Identify a transformation instruction, and analyze its semantics to decide, whether the context search is needed.
2. Perform a variable search, by first recovering missing context. I.e. initiate a search for origins of %eax.
3. Initiate a search for the storage location of the result.


## Key points

I feel like I am repeating the same thing over and over again, but after every repetition the ideas get more and more
clear, familiar and intuitive.

We start off by reiterating on Pins analysis pipeline, which consists of the following steps:

1. Analyse a block of code
2. If interesting, add extra instructions around the original block of code, or modify the original block of
code completely.
3. Submit the modified code for execution.

It can be seen, that such a model is essentially a JIT-modification of original assembly into new assembly.

We, thus, leverage this model and attempt a DAG extraction, which corresponds to program's execution.
The approach to be taken (at least before the revision) can be summarized in the following couple of steps:

1. During the instruction instrumentation, we search for the instructions that correspond to the variable transformation rules.
Such instructions could be basic binary instructions, e.g., "ADD", "MUL", etc or branch instructions, e.g. "CALL".
Each of these instructions is equipped with a grammar, which will be used in the subsequent steps.
2. If an instruction fits a transformation rule, we check it further semantically for validity. For example,
we would expect its arguments to be variables, or to be derived from variables, otherwise we discard the instruction
as a candidate for the transofrmation rule.
3. An important step is variable recovery, and storage identification. Most of the time binary ops are executed on the
register values directly. However, we are looking for some unique identifiers, therefore we formally define a variable as
a value that has its origin in memory.

IMUL mem %rax

First operand is directly a memory location, the second operand needs to be recovered.

%rax -> mem

We, thus, need to implement a recovery process, which will resolve %rax to a memory address. For that, instructions
upstream need to be analyzed (previous instructions need to be analyzed).
A similar process needs to be done for the storage identification, however, this time we would move downstream of instruction list
for analysis.
4. If the above process happens to be successful, this means that we identified memory locations for all the operands and the storage location,
which essentially, gives us a set of memory addresses, most likelt indirectly expressed through a value in some register, like %rbp and an offset, which
needs to be used to compute an effective memory address.

{(%rbp, -0x4)}, (%rbp, -0x8), (%rbp, -0xc)}, which semantically means {operand 1, operand 2, storage} = Nodes
A set of Nodes + {OpCode} should provide is with all the information to construct a subgraph.

From this point on, we can repeat the analysis, and connect subgraphs created in subsequent passes via the interface of out nodes of subgraph t-1 are in nodes of
subgraph t.
