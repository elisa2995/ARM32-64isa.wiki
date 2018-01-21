# SHA
From [Wikipedia](https://en.wikipedia.org/wiki/SHA-2): SHA-2 (Secure Hash Algorithm 2) is a set of cryptographic hash functions designed by the United States National Security Agency (NSA). Cryptographic hash functions are mathematical operations run on digital data; by comparing the computed "hash" (the output from execution of the algorithm) to a known and expected hash value, a person can determine the data's integrity. 

SHA-256 and SHA-512 are hash functions computed with 32-bit and 64-bit words, respectively. They use different shift amounts and additive constants, but their structures are otherwise virtually identical, differing only in the number of rounds.

We implemented SHA-256 on the 32 bit OS, following the wikipedia pseudocode that you can find [here](https://github.com/elisa2995/ARM32-64isa/blob/master/32bit/SHA256/pseudocodeSHA256.txt).

We did the same for SHA-512 on the 64 bit OS, with the pseudocode that you can find [here](https://github.com/elisa2995/ARM32-64isa/blob/master/64bit/SHA512/pseudocodeSHA512.txt).

Implementing these algorithms is all about following the rules, so there is not much to explain.
Anyways this was a good startpoint to see the differences between the two instruction sets:

<table>
<tr>
<th width=200>32 bit isa</th>
<th width=200>64 bit isa</th>
<th width=50>Comments</th>
</tr>
<tr>
<td><code>push {Rn, Rm}</code> 

<code>pop {Rn, Rm}</code></td>
<td><code>stp	Xn, Xm, [sp, #-16]!</code>

<code>ldp Xn, Xm, [sp], #16</code></td>
<td>In 64 bit isa there are not <code>push</code> and <code>pop</code> instructions, so to do these operations you have to directly store and load the values into the stack. You can take advantage of the instructions <code>stp</code> and <code>ldp</code> that allow you, respectively, to store and load 2 registers at a time (in this way it's easier to maintain the alignment of the stack, that has to be 16 bytes(example: lines 68, 86 sha256.s, lines 75,94 sha512.s))</td>
</tr>
<tr>
<td><code>bx lr</code></td>
<td><code>ret</code></td>
<td>In 64 bit isa there is an instruction <code>ret</code> that directly branches to the address contained in <code>lr</code> (<code>pc</code> <= <code>lr</code>) (example: line 87 sha256.s, line 95 sha512.s)</td>
</tr>
<tr>
<td><code>rsb Rn, Operand2</code></td>
<td><code>mov Xn, Operand2	</code>				 

<code>sub Xm, Xn, Xm </td></code>
<td>In 64 bit isa there is not an instruction that performs the reverse subtract without carry so you have to do it in two separate steps
(example: line 106 sha256.s, lines 117-118 sha512.s)</td>
</tr>
</table>
align
balign