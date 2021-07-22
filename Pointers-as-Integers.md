**NOTE: This page is highly outdated and does not reflect the current state of CHERI C/C++ as it exists today. Please see the [CHERI C/C++ Programming Guide](https://github.com/CTSRD-CHERI/cheri-c-programming) for an up-to-date and more complete guide.**

C evolved from BCPL, which did not differentiate pointer and integer values - a pointer was just an integer that you chose to use as an address.  C evolved to support machines with segmented memory and an abstract machine with a more abstract notion of a pointer.

In CHERI C, a pointer is a *memory capability*, an unforgeable value granting access to a range of memory and including an offset within that range.  This means that pointers are not integers and any casts between pointer and programmers must be more careful about casts between pointers and integer values than in implementations where, for example, `void*` and `long` have the same concrete representation.

`intptr_t` vs `__intcap_t`
--------------------------

The CHERI C compiler provides an `__intcap_t` built-in type (and an associated unsigned `__uintcap_t`).  In the *pure-capability ABI* (i.e. when all pointers and not those tagged with the `__capability` modifier are represented by capabilities), `intptr_t` is a `typedef` for `__intcap_t`.  In the *hybrid ABI*, `__uintcap_t` is available as a separate type and should be `typedef`'d to `intcap_t`.

In a conventional architecture, `intptr_t` is represented as an integer value, representing an address.  This means that all of the arithmetic operations work on it just as they would on, for example, a `long`.  In contrast, `__intcap_t` is represented as a memory capability and so operations are performed on the *offset*, not on the virtual address.  For addition, this is 

Provenance in casts
-------------------

CHERI C implements a *single provenance* model.  Pointers are created by either allocating memory (via `malloc`, global, or stack allocations), or by derivation from an existing pointer.  In the pure-capability ABI, casting an integer to a pointer type will not result in a useable pointer.  In every operation, the compiler must track *which* of the operands provides the provenance (i.e. from which operand should the rights to the associated memory be inherited).

C provides a small set of integer values that may be useful in storing pointer-derrived integers:

 Type         | Preserves Provenance? | Meaning
--------------|-----------------------|--------
`[u]intptr_t` | Yes                   | A pointer value in an integer variable. 
`size_t`      | No                    | An unsigned integer value able to represent any valid object size.
`ptrdiff_t`   | No                    | A signed integer value able to represent the difference between any two pointers.

In particular, note that CHERI C permits round trips from pointer to integer and back *only* via that `intptr_t` type (`intcap_t` in the hybrid ABI).  You may cast from a pointer to an `intptr_t` and back, and get the original value.  This is the *only* operation that the C specification permits, though in practice implementations are expected to do more.

Provenance in operations
------------------------

Any operations on `intptr_t` will inherit the provenance from the *left* side.  For example, consider:

```C
intptr_t a,b;
...
intptr_t c = a + b;
intptr_t d = b + a;
```

In this example, `c` and `d` will be different.  In particular, note that `c` will grant the same rights to memory as `a`, but will have the **offset** of `b` added to its offset.  Similarly, `d` will grant the same rights to memory as `b` and have the offset of `a` added to the offset of `b`.

Casting between `intptr_t` and integer types
--------------------------------------------

Casting from an `intptr_t` value to an integer type will give the address (base + offset) of that value.  Casting from an integer to an `intptr_t` will give a null capability with the offset set to the the integer value.  This ensures that both integers and pointers can be round tripped through `intptr_t`.  The difficulty comes when you are operating on a pair of `intptr_t` values, one derived from an integer and one from a pointer, especially in bitwise operations.

Consider this example (where `p` is a `char*`):

```C
// Round up to 8-byte alignment
while ((uintptr_t)p & 7)
{
	p++;
}
```

The `p++` operation will increment the offset of the pointer by one.  The loop condition will bitwise and the offset of `p` with `7`.  The implicit cast to a boolean value for the loop condition will give the address and *not* the offset, meaning that this will not terminate until the offset wraps and points to address 0.  At this point, the offset will be out of range and dereferencing the pointer will crash the program - not the desired intent.

This code can be fixed simply by doing this:

```C
// Round up to 8-byte alignment
while ((size_t)p & 7)
{
	p++;
}
```

Note that clang will warn for the first form, because this is a bitwise operation where one side is being implicitly cast to `__uintcap_t`.  If you actually want to do bitwise operations that provide valid pointers, then you can silence this warning by explicitly casting the other value.  For example, to round down the alignment, you would do:

```C
p = (char*)((uintptr_t)p & (uintptr_t)~7);
```

References
----------

Issues in porting Duktape to CHERI: [svaarala/duktape#530](https://github.com/svaarala/duktape/issues/530)