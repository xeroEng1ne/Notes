Definition:

    Z function for a string of size n is an array of size n, where z[i] is the length of longest prefix of the string which is equal to the prefix of suffix of the string starting at i.

Note, z(0) is generally not well defined, here is it assumed 0

## Efficient algorithm to calculate

Trivially can be calculated in O(n2)

*Segment match* : substring that coincide with a prefix of s
z(i) -> length of segment match starting at position i and that ends at position `i+z[i]-1`

==ALGORITHM==

- Keep the [l,r) indices of the rightmost segment match
- case 1:
    - i>=r -> the current position is outside of what we have already processed
    - compute z(i) with trivial algorithm, if `z[i]>0` , update index of rightmost segment, because it is guaranteed that the new `r=i+z[i]` is better than previous r
- case 2:
    - i<r -> the current position is inside the current segment match `[l,r)`
    - initial approximation : `z0[i]=min(r-i,z[i-l]`, then try to increment by running trivial algorithm. 

```cpp
vi z_func(string s){
    int n=s.size();
    vi z(n);
    int l=0,r=0;
    fo(i,1,n){
        if(i<r) z[i]=min(r-i,z[i-l]); //estimate
        while(i+z[i]<n && s[z[i]]==s[i+z[i]]){
            z[i]++;
        }
        if(i+z[i]>r){
            //update boundary
            l=i;
            r=i+z[i];
        }
    }
    return z;
}
```

### PROOF OF LINEAR TIME

We will show that each iteration of while loop will increase the right border r of the march segment

*Case 1* `i>=r`
Either while loop won't make any iteration (`s[0]!=s[i]`) or will make some iterations which will necessarily increase the right border r

*Case 2* `i<r`

We first initialize `z[i]=min(r-i,z[i-l])`, say z. Now either this estimate is correct, less or greater than the actual value

- z < r-i
    - No iteration of while loop, other wise it would be contradiction. We can calculate using `z[i-l]`

- z = r-i
    - while loop can make a few iterations, but each of them will increase r because we will start comparing from `s[r]`

- z > r-i
    - Impossible by definition of z

So for each iteration of inner loop, r pointer advances to the right. Since r can not be greater than n-1, the inner loop won't make more than n-1 iterations in total.


### Applications

**Search the substring**
- text -> t, pattern -> p ==> s=p+"#"+t, compute Z-function for s, then check `z[i+len(p)+1]==len(p)`

**Number of distinct substring in a string**


**String compression**

Z function is also very similar to [[Manacher's algorithm]]
