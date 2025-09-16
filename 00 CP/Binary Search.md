#### 1. Find Exact Value

- **Loop:** `while (l <= r)`
- **Logic:** `if (a[mid] == t) return mid;` then `l = mid + 1` or `r = mid - 1`.
- **Return:** `mid` inside the loop, or `-1` after.
#### 2. Find First True (lower_bound)
- **Loop:** `while (l < r)`
- **Logic:** `if (check(mid)) r = mid; else l = mid + 1;`
- **Return:** `l` after the loop.
#### 3. Find Last True
- **Loop:** `while (l <= r)`
- **Logic:** `if (check(mid)) { ans = mid; l = mid + 1; } else r = mid - 1;`
- **Return:** `ans` after the loop.

*HOW TO SEE?*
- If for a fixed pivot we can discard one of half, then binary search can be applied to it
- If the answer is true for say x, but also true for x+ε, where ε>0, then we can use binary search on answer.
- Apart from the regular usecases, Binary search can be applied on ans to check if that answer fits the range or not. 
    - Suppose you need to find an answer which follow certain rules and is atleast or atmost to something. Instead of finding the answer you can assume answer and check whether it is in the range. If it is outside we will look for another answer and if it fits we will make the bounds tighter.
- When the question asks for the maximum/minimum value such that some property is possible, check whether feasibility for a value x implies feasibility for all smaller/larger values. If yes, you can binary-search x and write a check(x)

### Kth Smallest Product of Two Sorted Arrays

Given two **sorted 0-indexed** integer arrays `nums1` and `nums2` as well as an integer `k`, return _the_ `kth` _(**1-based**) smallest product of_ `nums1[i] * nums2[j]` _where_ `0 <= i < nums1.length` _and_ `0 <= j < nums2.length`.

Constaints:
- `1 <= nums1.length, nums2.length <= 5 * 104`
- `-105 <= nums1[i], nums2[j] <= 105`
- `1 <= k <= nums1.length * nums2.length`

==Solution==

The value range of $nums_{1}​[i]×nums_{2}​[j] is [−10^{10},10^{10}]$. We perform a binary search over this product range to find the k-th smallest product. Let the current binary search value be v. We need to compute the number of products less than or equal to v, denoted as count. If count<k, then v is too small; otherwise, it is too large or just right.

To calculate the number of products less than or equal to v, we use another binary search. For each element $x_{1}​$ in $nums_{1}$​, we proceed as follows:

- If $x_{1}≥0$, then $nums_{2}​[j]×x1​$ forms a non-decreasing sequence. We use binary search to count how many products are ≤v.
    
- If $x_{1}​<0$, then $nums_{2}​[j]×x_{1}$​ forms a non-increasing sequence. In this case, we use binary search to find how many products are greater than v, denoted as t. Then, the number of products ≤ v is $n_{2}​−t$, where $n_{2}$​ is the length of $nums_{2}$​.
    

Summing these counts for all elements in nums1​ gives the total number of products less than or equal to v.

```c++
class Solution {
public:

	int f(vector<int>& nums2,long long x1,long long v){
		int n2=nums2.size();
		int left=0,right=n2-1;  
		while(left<=right){
			int mid=(left+right)/2;
			if(x1>=0 && nums2[mid]*x1 <= v || x1<0 && nums2[mid]*x1 > v){
				left=mid+1;
			}
			else{
				right=mid-1;
			}
		}
		if(x1>=0){
			return left;
		}
		else{
			return n2-left;
		}
	}

	long long kthSmallestProduct(vector<int>& nums1, vector<int>& nums2, long long k) {
		int n1=nums1.size();
		long long left=-1e10,right=1e10;
		while(left<=right){
			long long mid=(left+right)/2;
			long long count=0;
			for(int i=0;i<n1;i++){
				count+=f(nums2,nums1[i],mid);
			}
			if(count<k){
				left=mid+1;
			}
			else{
				right=mid-1;
			}
		}
	return left;
	}
};
```

Time -> $O(n_{1}\log(n_{2})\log C)$
Can be optimized to linear time by using Divide on conquer , [Read this](https://leetcode.com/problems/kth-smallest-product-of-two-sorted-arrays/solutions/6882683/kth-smallest-product-of-two-sorted-arrays/?envType=daily-question&envId=2025-06-25)


### Find number of intervals contained inside an interval

If the all the numbers are distinct, we can find the number of intervals contained inside an interval using binary search and sorting

1. **Sort the Intervals by end points**
    
 2. **Process Intervals and Use Binary Search**

- Maintain a vector `starts` of start points of intervals processed so far, always kept sorted.
    
- For each interval `(start, end)`:
    
    - Use `lower_bound` to find the number of intervals whose start is greater than or equal to the current interval's start.
        
    - The number of intervals contained within the current interval is the number of intervals in `starts` whose start is **greater than or equal to** the current start (since all ends are less than or equal to the current end due to sorting).
        
    - Insert the current start into `starts` at the correct position to keep it sorted (use `std::insert` with iterator from `lower_bound`).

```cpp
vi intervals_contained(vpi& arr){

	int n=arr.size();
	sort(full(arr),[](pi &a, pi& b){
		if(a.ss == b.ss){
			return a.ff < b.ff;
		}
		return a.ss < b.ss;
	)};

	vl starts;
	ll ans=0;
	fo(i,0,n){
		auto it = lower_bound(full(starts),arr[i].ff);
		ans+=starts.end()-it;
		starts.insert(it,arr[i].ff);
	}
	cout<<ans<<nl;
}
```

$Time : O(N^2)$ but we can optimize it using [[Fenwick Tree]] or by using [[Ordered Set]] 
