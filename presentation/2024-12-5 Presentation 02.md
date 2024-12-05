# Updates

- Graph construction via register and memory maps.
- Lazy proof of concept.
- Further outlook.


## Graph construction

To construct a graph we need a corresponding set of nodes N and corresponding set of
edges E.

In our case each node represents either a set of variables used to carry out some atomic
transofrmation or a set of nodes that are the results of those transformations. Hence,
we naturally have producing nodes and produced nodes. Those nodes are the nodes of the DAG
that we wish to extract.

We thus keep track of all the node initialzation and node producing events.
Each node also stores the reference to the nodes that produced it, thereby establshing
the edges.

<details>
  <summary>For a binary operation</summary>

In case of a binary operation the node producing rule is as follows:

```text
B: N x N -> N

for example:

fadd %eax, %edx # eax + edx -> edx

or

fadd -0x8(%eax), %edx # [eax - 0x8] + edx -> edx
```

Therefore, it is safe to say that when the transformation is invoked,
valid values (producing nodes) must be present in the registers used as operands.

Hence, if we faithfully track all IO to registers and memory, then at the moment of analysing
a transformation instruction we must be in possesion of all the information needed to construct
a proper subgraph.

</details>


## Lazy proof of concept

A small demo.


## Further outlook

- Finally add trig routines etc. to the list of producing transformations.
- Develope a demo use case within the context of a Newtons's method.
  The idea is effectively to invoke the target binary with the cli args that provide the name of the function from which to bootsrtrap the instrumentation.
- Potentially start writing a document about it.
