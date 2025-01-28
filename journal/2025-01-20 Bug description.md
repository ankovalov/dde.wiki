# Encountered bugs

So there are some nuances that need to be taken good care of, since they invalidate interesting application avenues for the
dde. Specifically the issue related to constructing a graph of a particular function, and then correctly returning and assigning
the computed value back on the caller's side. 

For example the following program would not yield a desired graph representation:

```text
double f(double x) {
/*
The computation of the final expression will be chopped up by the compiler into some binary arithmetic operations.
For example it could split it as follows

1. 3.0 * x -> v0
2. v0 * x -> v0
3. v0 - 4 -> v0

This is effectively some kind of accumulator.
Most likely v0 would be at the top of the stack by the end of the computation holding the resultant
value. After that the compiler will proceed to dump it into some memory location, then loading it
back into a register dedicated specifically by the ABI for holding the return values.
*/

  return 3.0 * x * x - 4;
}

/*
- This most likely will invoke the fldz instruciton to load the 0 onto FPU stack.
- Then it would pop this value off the stack into some RAM location.

Such a set of instructions will influence the state of the runtime structures that we allocated to mimic the FPU stack
and Memory. So in the same order:

- The above will create a new noad and put it on the stack.
- Then this node will be placed also persisted to the memory structure, by probably extracting the stack::top()
*/
double y = 0;

/*
The return value is now transferred from the special ABI dicateted register into the RAM location
of y variable. The trouble here is to understand that we want the node to be kept, i.e. the hash of
the node to be preserved, and only the value tobe overriten. But how at the same time we do not want
to affect the scenarios, where the desired full overrides are happening. What are the desired
overrides? Tbd...

*/
y = f(x);
```

The next annoying issue is that compiler sometimes decides to do some annoying optimization, which
is best explained with an example:

```text
double x = 3.0;
double y = 3.0 * x;

A compiler would spot that 3.0 as a constant is equal in value to x, and would instead issue an
instruction equivalent to x*x, which really messes with the derivative evaluation, since it is clear
that contextually we do not want the 3.0 * x has a different derivative to 3.0 * x.
```

Last but not least is the issue with FPU stack operating on registers both as source and destination.
This is just a bug in my program that I have to address. It arises when values like x * x
are computed.
