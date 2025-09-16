Used to find all sub-palindromes in O(N)

Gives an array which we can use to find 2 values:
- if (l,r) is a palindrome or not
- largest palindrome with (i,odd)

In general, this problem can be solved using [[String Hashing]] in `O(nLogn)` or [[Suffix Trees]] and fast LCA in `O(n)`

==ALGORITHM==

Trivially -> `O(n^2)`
For each center position i, it tries to increase the answer by one as long as it's possible, comparing a pair of corresponding characters at time

To find all the sub-palindromes with odd len, -> d_odd()
Similar to [[z-function]], maintain the exclusive border (l,r) of the rightmost found sub-palindrome.

- i -> index of center of current palindrome
- if the size of palindrome centered at i is x, d_odd(i) = (x+1)/2

For even palindromes we modify the string such that even centers also become odd centers
`aabbaa` -> `#a#a#b#b#a#a#`

```cpp
vi manacher(string s){
    string t;
    for(auto c:s){
        t+=string('#')+c;
    }
    t+=string('#');
    int n=s.size();
    t="$"+t+"^";
    vi p(n+2);

    int l=0,r=1;
    fo(i,1,n+1){
        p[i]=min(r-i,p[l+(r-i)]);
        while(s[i-p[i]]==s[i+p[i]]){
            p[i]++;
        }
        if(i+p[i]>r){
            l=i-p[i];
            r=i+p[i];
        }
    }

    return vector<int>(begin(p)+1,end(p)-1);
}
```

- if i>=r -> use trivial algorithm
- if i<r:
    - find the mirror position of i, j=l+(r-i)
    - we can first estimate d_odd(i)=d_odd(j) almost always with an exception when *inner palindrome reaches the border of outer one* -> j-d_odd(j)<=l (or i+d_odd(i)>=r), because the symmetry outside is not guaranteed.
    - hence we bound it by r-i in this case
