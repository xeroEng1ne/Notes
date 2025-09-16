
## Types of state
- **Atomic** : Indivisible states
- **Propositional** : State variables
- **Relational** : States describe objects
- **First Order** : functions over objects

*Atomic Agent* :
Input -> set of states, operators, start state, goal state
Output -> Path

Limitations : Can not model stochastic actions and resticts the formulation to a single agent perspective
## Search Strategies

- **Completeness** : Does it always find a solution if one exists
- **Time Complexity** : Number of nodes generated
- **Space Complexity** : Max number of nodes in memory
- **Optimality** : Does it always find a least cost solution
- **Systematicity** : Does it visit each state at most once

*params* 
b -> max branching factor
d -> depth of the least cost solution
m -> maximum depth of state space

### DFS

- *Complete?* : No (m can be infinite)
- *Time?* : $O(b^m)$
- *Space?* : $O(bm)$

### BFS

- *Complete?* : Yes
- *Time?* : $O(b^d)$
- *Space?* : $O(b^d)$
- *Optimal?* : Yes, if all cost=1


### Uniform Cost Search

- *Complete?* : No (m can be infinite)
- *Time?* : $O\left( b^\left( \frac{c}{e} \right) \right)$ c-> optimal cost, e-> lowest cost
- *Space?* : $O\left( b^\left( \frac{c}{e} \right) \right)$ 
- *Optimal?* : Yes

### Beam Search
Maintain a constant sized frontier and whenever the frontier becomes large -> prune the worst node
*Complete?* -> No

### Iterative Deepening Search

>
 for depth <- 0 to $\infty$ do
	result <- DLS(problem,depth)
	if result $\neq$ cutoff then return result

DLS -> Depth Limited Search : DFS till a fixed depth
- *Complete?* : Yes
- *Time?* : $(d+1)b^0 + db + (d-1)b^2 + \dots + b^d = O(b^d)$
- *Space?* : $O(bd)$
- *Optimal* : Yes, if costs are same
	- Can be modified to explore uniform cost tree (iterative lengthening)
- *Systematic?* : No

### Bidirectional Search

Forward : if fan out is lower | Backword : if fan in is lower
Applicable when generating predecessors is easy and there are only a few goal states

- *Complete?* : Yes
- *Time?* : $O\left( b^\left( \frac{d}{2} \right) \right)$
- *Space?* : $O\left( b^\left( \frac{d}{2} \right) \right)$
- *Optimal?* : Yes

Next --> [[Informed Search]]
