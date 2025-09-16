MAX VERSION:
```python
function HILL-CLIMBING <- return a state thais a local maximum
	input: problem
	local variables: current node, neighbour node
	
current <- MAKE-NODE(INITIAL-STATE[problem])
loop do
	neighbour <- a highest valued successor of current node
	if VALUE[neighbour] <= VALUE[current] then return STATE[current]
	current <- neighbour
```

For min version the inequalities will be reversed

- A loop that continously moves towards increasing value
	- terminates when a peak is reached (aka greedy local search)
- Value can be either objective function value or heuristic function value
- Does not look ahead of the immediate neighbours
- Can randomly choose among the set of best successors if their multiple best values

*Hill climbing gets stuck in local minima but gives result fast*
For successful iteration of 8-queen problem it took 4 steps and for failure 3 steps

### Tabu Search

- Prevent returning quickly to the same state
- Keep fixed length queue (tabu list)
- Add most recent state to queue, drop oldest
- Never make the step that is currently tabu'ed\

Usually keep a constant size of list (100)

### Enforced Hill Climbing

Escaping Shoulder/local optima

- Perform bfs from a local optima to find the next state with better h function
- Find something better and jump to it
- Typically, long period of exhaustive search, bridged by relatively quick periods of hill-climbing

Middle ground b/w local and systematic search

-----

These alogrithms now don't have a proper definitition for termination condition so we usually *bound it on time*, that in given time what is best solution the algorith can reach to.

There were some asymptotically complete algorithms in [[Local Search]] and we can combine them with these ideasd

## Stochatic Variations

- Random selection among the uphill moves
- The selection probability can vary with the steepness of the uphill moves

To avoid getting stuck in local minima
- Random walk hill climbing
- Random restart hill climbing
- Hill climbing with both

**Random Walk Hill Climbing**:
Greedy: With prob p move to neighbour with largest value
Random: with prob 1-p move to a random neighbour

**Random Restart Hill Climbing**:
Variations:
- For each restart, run until termination vs. run for a fixed time
- Run a fixed number of restarts or run indefinitely

Say each search has a prob p of success then the expected number of restarts needed is 1/p.


## Simulated Annealing

Physics inspired twist on random walk
obejective funtion: $\delta$ 
- Identify quality of moves but pick on randomly
- if $\delta>0$ then move to that state
- otherwise move to this state with prob proportional to $\delta$ (worse moves with large neg $\delta$ are picked less often)
- To prevent escaping from local maxima, over time make it less likely to accept locally bad moves

```python
function SIMULATED-ANNEALING(problem, schedule) return a solution state
	input: problem # a problem
		schedule # a mapping from time to temperature
	local variables: current, next # nodes
					T # temperature controlling the prob of down step
	current <- MAKE-NODE(INITIAL-STATE[problem])
	for t <- 1 to inf do
		T <- schedule[t]
		if T=0 then return current
		next <- a randomly selected successor of current
		E <- VALUE[next]-VALUE[current]
		if E > 0 then current <- next
		else current <- next only with prob exp(E/T)
```


Read [[Local Beam Search]]
