# Further steps

With the basic concept out of the way, I need to add some extensions, and handle certain nuances to
make the program more interesting.


## Roadmap

1. Convert immediates to node operands for completion of the int binary op support.
2. Add floating point ops support.
2. (*) For now completely swap ints for fps.
3. Add support for the call differentiable symbols, e.g. trig functions.
4. Develope a use case program. I think we might be interested in exploring the fact
that Pin shares memory with the target executable.
  - We take a target symbol as an arg, and instrument everything that branches out of this symbol.


## Bug fixes of the current implementation

- [x] Working with memory loads that are referenced through the RIP register is a bit painful,
since PIN stores the current state of the processor, and thus during the analysis RIP value
is not the one intended for the instruction. Use IARG... dedicated for accessing effective memory
addresses.
- [ ] Slightly refactor handlers, currently it feels pretty messy. Maybe it would be nice to move them
to different files.
