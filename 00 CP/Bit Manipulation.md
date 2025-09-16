

General tips:
- Instead of a looking for a general number n, try for some specific number $n=2^k$ 
- To convert a linear solution to a log solution, we need to jump in powers of 2
- For some $n=2^k$ there are $2^k / 2^i$ segments of 0 and 1 for the `i-th bit` in total from 0 to n

---

## General 

`-n` is the twos complement negation of n.
In two's complement `n & -n` always isolates the least significant 1-bit of n.


## XOR Operations
XOR and additon are equivalent in terms of *paritry*
for example: 


- even + even = even | even ⨁ even = even
- odd + odd = even | odd ⨁ odd = even
- even + odd = odd | even ⨁ odd = odd

We can cancel a XOR operation with doing XOR again as:
- a ⨁ a = 0
- a ⨁ 0 = a

Using this fact we can find the XOR of a range for a static array using *Prefix XOR* -> $p_{i} = a_{1} ⨁ a_{2} .. ⨁ a_{i}$ then for [l,r] -> $a_{l} ⨁ a_{l+1} .. ⨁ a_{r}$ = $p_{r} ⨁ p_{l-1}$ 

## Some properties using bitwise operation

- a|b = a⊕b + a&b
- a⊕(a&b) = (a|b)⊕b
- b⊕(a&b) = (a|b)⊕a
- (a&b)⊕(a|b) = a⊕b

*Addition*
- a+b = a|b + a&b
- a+b = a⊕b + 2(a&b)

*Subtraction*

- a-b = (a⊕(a&b))-((a|b)⊕a)
- a-b = ((a|b)⊕b)-((a|b)⊕a)
- a-b = (a⊕(a&b))-(b⊕(a&b))
- a-b = ((a|b)⊕b)-(b⊕(a&b))


