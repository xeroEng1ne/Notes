
## Adversarial Search 

Games are different than search problems as the opponent is unpredicatable

![[Pasted image 20250904005922.png]]

States : board configurations
Initial state : the board position and which player will move
*Successor Function* : returns list of (move, state) pairs, each idicating a legal move and the resulting state
Terminal Test : determines when the game is over
*Utility Function* : Gives numeric value in terminal states

## Mini-Max

*Backed-up value*
- of a max position : the value of it's largest successor
- of a min position : the value of it's smallest successor

![[Pasted image 20250904010649.png]]

It is similar to DFS

```python
function MINIMAX-DECISION(state) return an action
	v <- MAX-VALUE(state)
	return the action SUCC(state) with value u

####################################################################
function MAX-VALUE(state) return a utility value
	if TERMINAL-TEST(state) then return UTILITY(state)
	v <- -inf
	for a,s in SUCC(state) do:
		v <- MAX(v,MIN-VALUE(s))
	return v
	
#####################################################################
function MIN-VALUE(state) return a utility value
	if TERMINAL-TEST(state) then return UTILITY(state)
	v <- inf
	for a,s in SUCC(state) do:
		v <- MIN(v,MIN-VALUE(s))
	return v
```

Complete : yes (is tree is optimal)
Optimal : Yes is optimal opponent
Time : O($b^m$)                               Space : O(bm)

But it performs very bad and we can improve the time using [[Alpha-Beta Pruning]] 