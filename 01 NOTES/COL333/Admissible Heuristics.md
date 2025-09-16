
**DOMINANCE**:
	if $h_{2}(n)\geq h_{1}(n) \ \forall \ n$ (both admissible) then $h_{2}$ dominates $h_{1}$ 
	$h_{2}$ is better for search

*Relaxed Problem* : Easier version of a problem with lesser constraints

The cost of an optimal solution in the relaxed setting is always is an admisible heuristic for the original problem
>[!info]- WHY?
>Every solution of the original problem is also a solution to the relaxed problem. And all the solution which are not the solution of relaxed problem are also not the solution of the original problem. 
>The cost of relaxed problem would be lesser (for minimizing problems) than the original as it has lesser constraints than the original problem

For example:
Manhattan distance heuristic (h2) is generally more effective than the number of misplaced tiles heuristic (h1) for 8-puzzle as it's more informed and dominates h1
### Pattern Database Heuristics

![[Drawing 2025-08-22 02.23.46.excalidraw|center]]

A pattern database is a complete set of such positions, with associated
number of moves

- The main idea is that we still do the relaxations but also consider the some constraint between the relaxed nodes currently in the state (ex: 24 puzzle)
	- Entire database is computed with one backward bfs from goal
	- All non pattern tiles are same but all moves are counted
	- The first time each state is encountered, the total moves so far is stored
	- Once computed the same table is used for all problems with the same goal state

![[Pasted image 20250822023900.png]]

Overall heursitic is max(red tiles, blue tiles)
We don't take sum as it can lead to double counting, but we want sum
*Fix*: Never count blue tiles while making red tiles moves

- Manhattan distance heuristic is a special case as each tile is treated as an individual pattern with precomputed costs.

### Additive Pattern Databases

- We count only moves of the pattern tiles, ignoring non pattern moves
- If no tile belongs to more than one pattern, then we can add their heuristic values
