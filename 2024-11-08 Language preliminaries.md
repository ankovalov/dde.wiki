# Formal language analysis

Formal languages is a group of tokens(expressions) that are combined into
idea expressive structures, i.e. programs. Languages are expressed as strings,
here we do not care about encoding, and assume that the data encoding stack
already knows how to handle atomic tokens (characters) properly.

- Characters are atomic objects
- Expressions are elemental objects


## Grammars

Language grammars define rules on how to combine its expressions into meaningful
statements. Formal languages lend themselves particularly well into structred
grammars aka context free grammars.

There is a beauty of recursion embedded, where expressions are defined in terms of
themselves or other non-terminal expressions, until a terminal expression is reached.

Hence, in such a formal language setting understanding equates to parsing.


## First step - tokenization

A tokenizer is essentially a function (in mathematical or programming sense) that maps
a set of raw atoms into a set of raw expressions. It's goal is essentially to scan an
atom stream and combine it into allowed elemental structures of the language.

It is important to note that it does not enforce any meaning onto the sequence
of tokens. E.g. a sequence of atoms comprising a program file may result in a
correct sequence of tokens. This, however, does not mean that those tokens are
combined in a meaningful fashion.


## Second step - combination (parsing more formally)

To address the question of meaning, we need to make sure that a sequence of tokens is
grouped in accordance with the formal structure aka grammar of our language.


