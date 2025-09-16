
In [[Uninformed Search]] the algorithms are kinda checking all posibilities to reach to the goal, so we need to add some *intuition* to our search

## Heuristic Search

Be **Smart** about what path to search
> Main differnece : Some more information

**How to formally specify?** : A node is selected for expansion based on an evaluation function that estimates cost to goal

### General Tree Search Paradigm

```cpp
function tree-search(root)
	fringe <- succ(root)
	// G: explored <- empty
	while(notempty(fringe)){
		node <- remove-first(fringe) //lowest f value
		state <- state(node)
		if goal-test(state) return solution(node)
		// G: explored  <- insert(node,explored)
		fringe <- insert-all(succ(node),fringe)//G: if not explored 
	}
	return fail
end tree-search
```

**When do we know we have found our goal?** : When we remove the node from the fringe

----

### Best First Search

Use an evaluation function f(n) for node n and always choose node from fringe that has lowest f value

*Implementation* : Order the nodes in fringe in decreasing order of desirability (Heap)

BFS : f(n) = depth(n)
Unifom cost search : f(n) = the sum of edge costs from the start to n

*Define* 
	g(n) : cost from start to n, h(n) : guess of cost n -> goal

#### Greedy Best first search

- Evaluation function f(n)=h(n) (*heuristic function*)
- e.g., $h_{SLD}(n)$ = straight line dist from n to goal
- GBFS expands the node that appears to be closest to goal

*Complete?* : NO, can get stuck in loops
*Time?* : $O(b^m)$ : *Space?*  (better h can improve this)


### Branch and Bound

2 mechanisms
- *BRANCH* : A mechanism to generate branches when searching the solution space
	- Heuristic strat for picking which one to try first
- *BOUND* : A mechanism to generate a bound so that many branches can be terminated

Systematic but expands suboptimal nodes also

DFS B&B is incomplete

-----

[[A* Search]]


