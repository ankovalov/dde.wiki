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
