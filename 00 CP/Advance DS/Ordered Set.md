Ordered set is similar to `std::set` but it has two additional features. 

**order_of_key** : Finding number of elements smallet than x in the set `a.order_of_key(x)` $O(\log N)$
**find_by_order** : Finding the element present at the i-th index in the set. `*a.find_by_order(x)` $O(\log N)$

To use the ordered set:

```cpp
#include <ext/pb_ds/assoc_container.hpp>
using namespace __gnu_pbds;

template<typename T>
using ordered_set = tree<T,null_type,less<T>,rb_tree_tag,tree_order_statistics_node_update>;

```

use `less_equal<T>` to have non distinct values and `greater<T>` for descending order instead of ascending.