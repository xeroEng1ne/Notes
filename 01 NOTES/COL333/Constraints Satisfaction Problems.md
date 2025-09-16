Standard search problem:
	state is a black box that supports goal test, eval, suc

**CSP**  
*state* : defined by variables Xi from values from domain Di
*Goal test* : set of constraints specifying allowable combinations of values for subsets of variables

### Constraint Graph

**Binary CSP* : each constraints relates at most two variables
*Constrain Graph* : node are variables, arcs shows constraints

**Varieties of Constrains** -> Unary, Binary, Higher-order, preferences


![[Pasted image 20250910235717.png]]

## Backtracking Search

```python
function BACKTRACKING-SEARCH(csp) returns solution/failure
    return RECURSIVE-BACKTRACKING({},csp)
function RECURSIVE-BACKTRACKING(assignment,csp) returns soln/failure
    if assignment is complete then return assignment
    var <- SELECT-UNASSIGNED-VARIABLE(VARIABLES[csp],assignment,csp)
    for each value in ORDER-DOMAIN-VALUES(var,assignment,csp) do
        if value is consistent with assignment given CONSTRAINTS[csp] then
            add {var=value} to assignment
            result <- RECURSIVE-BACKTRACKING(assignment,csp)
            if result!=failure then return result
            remove {var=value} from assignment
    return failure
```


**Improving backtracking**
- Which var should be assigned next?
- In what order should it's values be tried?
- Can we detect inevitable failure early?
- Can we take advantage of problem structure?

*Minimum remaining values* : choose the var with the fewest legal values
*Degree heuristic* : Tie breaker among MRV -> choose the variable with the most constraints or remaining variables
*Least constraint value* : Given a variable choose the least constraining value

## Forward Checking

Idea : Keep track of remaining legal values for unassigned variables. Terminate search when any variable has no legal values

![[Pasted image 20250911014020.png]]

**Constraint propagation**

Forward checking propagates info from assigned to unassigned variables, but doesn't provide early detection for all failures
- Constraint propagation repeatedly enforces constraints locally

**Arc consistency**

X -> Y is consistent *iff* for every value of x of X there is some allowed y in Y

If X loses a value, neighbours of X need to be rechecked -> detects failure earlier then forward checking

*k-consistency* : checks consistency for the set of size k
1-consistency ==> node consistency
2-consistency ==> arc consistency 
3-consistency ==> path consistency


```python
function AC-3(csp) returns the CSP, possibly with reduced domains
    inputs: csp,binary CSP with variables {X1, X2, ... Xn}
    local vairables: queue of arcs, intially all the arcs in csp

    while queue is not empty do
        (Xi,Xj) <- REMOVE-FIRST(queue)
        if REMOVE-INCONSISTENT-VALUES(Xi,Xj) then
            for each Xk in NEIGHBOURS[Xj] do
                add (Xk,Xj) to queue

fucntion REMOVE-INCONSISTENT-VALUES(Xi,Xj) returns true iff succeeds
    removed <- false
    for each x in DOMAIN[Xi] do
        if no value y in DOMAIN[Xj] allows (x,y) to satisy the constraints Xi <-> Xj
            then delete x from DOMAIN[Xj]; removed <-true
    return removed
```

O(n2d3), can be reduced to O(n2d2) -> detecting all is *NP-HARD*

## Problem structure

Suppose each subproblem has c vairables out of n total
Worst case solution : $n/c.d^c$, linear in n

**TREE STRUCTURED CSP**

*Theorem* : if the constraint graph is tree, the CSP can be solved in O(nd2) ( <<< O(n^d))
Algo:
- Choose a var as root, order variables from root to leaves in topological sorting
- For j from n down to 2, apply REMOVE-INCONSISTENT(Par(Xj),Xj)
- For j from 1 to n, assign Xj consistently with Par(Xj)

#### Nearly tree-structured CSPs

![[Pasted image 20250911021429.png]]j

Cutset conditioning : instantiate a set of vars such that the remaining constraints graph is tree
Cutset size c => runtime $O(d^c.(n-c)d^2)$, very fast for small c

## Iterative algorithms for CSPs

To apply to CSPs:
- allow states with unsatisfied constraints
- operators reassign variable values

Variable selection: randomly select any conflicted variable
Value selection by min-conflicts heuristic:
- hill climb with h(n) = total numbers of violated constraints


