
A type of [[Informed Search]] algorithm

*Idea:* avoid expanding paths that are already expensive
$$
f(n)=g(n)+h(n)
$$
>[!info]- Admissible Heuristics
>(For minimization problems: )
>- A heuristic function h(n) is *admissible* if for every node n, $h(n)\leq h^{*}(n)$, where h* is the *true* cost to reach the goal state from n
>- An admissible heuristics *never overestimates* the cost to reach the goal, : *Optimistic*
>- Ex: $h_{SLD}(n)$ -> Never overestimates the actual road distance

For more details: [[Admissible Heuristics]]
==**Theorem**== : If h(n) is admissible, A* using `TREE-SEARCH` is optimal
For graph search version admissibility is necessary but not sufficient

>[!info]- Consistent Heuristics
>- h(n) is *consistent* if for every node n and every succ n' due to legal action a: 
>	- h(n) <= c(n,a,n') + h(n') {triangle ineq.}

***Lemma*** : Every consistent heuristic is also admissible
==*Theorem*== : If h(n) is consistent, A* using `GRAPH-SEARCH` is optimal


### Proof of Optimatility of (Tree) A*

![[Drawing 2025-08-22 00.27.50.excalidraw]]



Assume h is admissible.
Say some sub optimal goal state G2 has been generated and is on the frontier. Let n be an unexpanded state such that n is on an optimal path to the optimal goal G.

**Focus on G2**:
$f(G_{2})=g(G_{2})$ since $h(G_{2})=0$
$g(G_{2})>g(G)$ since $G_{2}$ is suboptimal

**Focus on G**:
$f(G)=g(G)$ since $h(G)=0$ -> $f(G_{2})>f(G)$

**Focus on n**:
$h(n)\leq h^{*}(n)$ since h is admissible  ==>  $g(n)+h(n)\leq g(n)+h^{*}(n)$
now, $f(n)=g(n)+h(n)$ and $f(G)=g(n)+h{*}(n)$ by assumption
==> $f(n)\leq f(G)$

Hence $f(G_{2})>f(n)$ and A* will never select G2 for expansion, which is contradiction

*Complete?*: Yes (unless there are infinitely many nodes with f<=f(G))
*Time*: Exp *Space*: Keeps all nodes in memory
*Optimal*: Yes (depending upon search algo and heuristic property)

- An admissible but not consistent heuristic insufficient for graph search A* as the algo might find a suboptimal path to a node first and fail to re-explore it when a better path is found later.

## Iterative Deepening A*

To solve the memory issue

```python
while(solution not found){
	do dfs but prune when cost(f) > current bound
	increase bound
}
```


Never expands a node with f>optimal cost but not systematic like [[Depth First Branch and Bound]] 

## Non-optimal variations

#### Weighted A*

- $f(n)=g(n)+w.h(n)$ where w>1 (typically 5)
- solution quality bounded by w for admissible h


Next --> [[Local Search]]
