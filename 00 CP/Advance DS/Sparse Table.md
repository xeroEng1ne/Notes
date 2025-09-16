
Can be only used on *static arrays*. Can answer most range queries in $O(\log n)$ . Main use: --> **RMQ in $O(1)$** 

### Intuition

Any non-negative number can be uniquely represented as a sum of decreasing powers of two. This is just a variant of the binary representation of a number. For a number  $x$  there can be at most  $\lceil \log_2 x \rceil$  summands.

By the same reasoning any interval can be uniquely represented as a union of intervals with lengths that are decreasing powers of two with
$\lceil \log_2(\text{length of interval}) \rceil$  many intervals.

The main idea behind Sparse Tables is to precompute all answers for range queries with power of two length. Afterwards a different range query can be answered by splitting the range into ranges with power of two lengths, looking up the precomputed answers, and combining them to receive a complete answer.

```cpp
int st[logN+1][MAXN]; // logN -> log2(MAXN)

copy(all(arr),st[0]);

fo(i,1,logN+1)
	for(int j=0;j+(1<<i)<=n;j++)
		st[i][j]=f(st[i-1][j],st[i-1][j+(1<<(i-1))]);
```

*Precomputation in $O(n\log n)$*
f : depends on function, it can be sum, min, max etc

### RMQ

```cpp
int st[logN+1][MAXN]; // logN -> log2(MAXN)

copy(all(arr),st[0]);

fo(i,1,logN+1)
	for(int j=0;j+(1<<i)<=n;j++)
		st[i][j]=min(st[i-1][j],st[i-1][j+(1<<(i-1))]);
// for range [l,r]
int k=log2(r-l+1);
int mn=min(st[l][k],st[r-(1<<k)+1][k]);
```

