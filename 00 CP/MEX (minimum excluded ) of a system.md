Given an array A of size N, mex is the minimum non-negative element that is not present in the array.


==NOTE== : mex(arr) <= N

### MEX for static array:

We can find mex of an array in $O(n)$ time with the help of boolean array:

```cpp
int mex(vector<int> const& A){

	bool used[MAX_N+1]={0};

	for(int x:A){
		if(x<=MAX_N){
			used[x]=true;
		}
	}

	int result = 0;
	while(used[result]){
		result++;
	}
	
	return result;
}
```

### MEX with array updates:

One approach would be take the frequency of each number from 0 to N, and build a tree-like data structure over it, e.g. [[Segment Tree]] or a [[Treap]]. 
Each node represents a range of numbers, and together to total frequency in the range, you additionally store the amount of distinct numbers in that range. It's possible to update this data structure in $O(\log N)$ time, and also find the MEX in $O(\log N)$ time, by doing a binary search for the MEX.

Another approach -> Use  `map` and `set.` 
- With a `map` -> remember the frequency of each number
- With the `set` we represent the numbers that are currently missing from the array. Since a `set` is ordered, `*set.begin()` will be the MEX. 
 
In total we need  $O(N \log N)$  precomputation, and afterwards the MEX can be computed in  $O(1)$  and an update can be performed in  $O(\log N)$ . 

```cpp
class Mex {
private:
    map<int, int> frequency;
    set<int> missing_numbers;
    vector<int> A;

public:
    Mex(vector<int> const& A) : A(A) {
        for (int i = 0; i <= A.size(); i++)
            missing_numbers.insert(i);

        for (int x : A) {
            ++frequency[x];
            missing_numbers.erase(x);
        }
    }

    int mex() {
        return *missing_numbers.begin();
    }

    void update(int idx, int new_value) {
        if (--frequency[A[idx]] == 0)
            missing_numbers.insert(A[idx]);
        A[idx] = new_value;
        ++frequency[new_value];
        missing_numbers.erase(new_value);
    }
};
```


## Properties:

For any array with non negative integers of size n, MEX lies in range [0,n]. 
Changes in the array -> Suppose we remove k elements from the array, so how the MEX is affected?

For a value m (0≤m≤n) to be the MEX after **exactly** k deletions the  
following must hold:

1. Every number 0 … m – 1 must still be present at least once, otherwise m  
    would not be the first missing number.  
    -> freq[x] > 0 for all x < m – otherwise m is impossible for _any_ k.
    
2. Every occurrence of m must be deleted.  
    -> we must delete at least Lₘ = freq[m] elements.
    
3. Apart from keeping one copy of each x < m nothing else is compulsory,  
    therefore we can delete all the other n – m elements if we want.  
    -> we can delete at most Rₘ = n – m elements.
    

Hence, **m can be the MEX after k deletions iff**

 -  freq … freq[m – 1] are all positive, and  
 -  freq[m] ≤ k ≤ n – m.

In other words, for every feasible m we obtain a closed interval

 Iₘ = [Lₘ,Rₘ] = [freq[m],n-m].

Our task reduces to:

 “Given up to n+1 intervals Iₘ on the axis k = 0 … n,  
  count for every k how many intervals cover k.”

That is a standard [[Prefix Sum#Difference Array|Differnce Array]]   (sweep-line) job in O(n) using [[Prefix Sum]] 