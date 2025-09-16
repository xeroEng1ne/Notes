
There can be 2 ways to iterate the dp solution, `bottom up -> tabulation` and `top down -> memomization`

For a particular dp recurrence relation, we can do it by two ways

*pull dp* -> where we pull answers from lowers indices
*push dp* -> where we push the answer of current index to larger indices. Pull dp is more common but here is an [example](https://codeforces.com/problemset/problem/1350/B) of push dp


### Bitmask DP 

Extremly useful to condense the subsets into bitmasks and then using those as the smaller subproblem. For a bitmask you can find the top most set bit, say *FirstBit* unset it to find the answer of the smaller subproblem:

```cpp
dp[mask]=dp[mask^(1<<FirstBit)]+someFunc()
```

Check out [this](https://codeforces.com/contest/1646/problem/C) problem for the idea

