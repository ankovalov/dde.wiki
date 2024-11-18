# Programs structure

```
MOV (%rbp - 0x4) %eax   // Prepare a variable
IMUL (%rbp - 0x8) %eax  // Carry out the transformation
MOV %eax (%rbp - 0xc)   // Store to destination
```

The above example is what we are capable of handling at the moment. This is essentially the simplest stack based allocation.
Here we adhere to a very simple identification grammar. We would extend our grammars for transofrmation identification to
support more use cases.

Hence, this would be a proposition to move forward - use grammar based approach to identify transformations, and to
perform variable recovery and destination identification.
