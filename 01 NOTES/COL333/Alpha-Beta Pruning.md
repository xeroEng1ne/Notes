
Used to speed up a depth-first [[Mini-Max]] algorithm

alpha : *lower bound* on the value that a max node may ultimately be assigned *($v\geq \alpha$)* 
beta : *upper bound* on the value that a minimizing node may ultimately be assigned *($v\leq \beta$)*

```cpp
MinVal(state, alpha, beta){
	if(terminal(state))
		return utility(state)
	for (s in children(state)){
		child=MaxVal(s,alpha,beta);
		beta=min(beta,child);
		if(alpha>=beta) return child;	
	}
	return best child(min);
}

MaxVal(state, alpha, beta){
	if(terminal(state))
		return utility(state)
	for (s in children(state)){
		child=MinVal(s,alpha,beta);
		alpha=max(alpha,child);
		if(alpha>=beta) return child;	
	}
	return best child(max);
}
```


![[Pasted image 20250904012131.png]]

- Pruning does not affect final result
- Good move ordering improves the effectiveness of pruning
- perfect ordering -> $O(b^{b/2})$ 
- *Meta reasoning*

$$
Normal : T(m) + b.T(m-1) +c \to T(m) = O(b^m)
$$
$$
Pruning : T(m) = T(m-1) + (b-1)T(m-2) + c \to T(m) = O(b^{m/2})
$$

## Cutoff Search

Even after pruning, we might not be able to afford to compute the full search tree, so  we cutoff the tree after some plies and then see who is at a better position

Terminal -> Cutoff                 Utility -> Eval

### Evaluation Functions

Used to tell how good the current state is

**Example: Samuel's checker-Playing Program**
It uses a linear evaluation function: f(n) = w1f1(n) + ... + wmfm(n)

-  In learning mode:
- Computer acts as 2 players -> A and B
- A adjusts it's coeff after every move
- B uses the static utility function
- if A wins, it's function is given to B


### Further problems

Taking example of chess, we can use *Start and End game databases* for the initial and final nodes, the main challenge is the middle game as there are many possibilities there

**Problem with fixed depth searches**
It can happen then we took our decision based on current depth but the immediate or the next few moves could be catastrophic

This is known as *The Horizon Effect*

![[Pasted image 20250904014928.png]]

SOLUTIONS: 
- *Feed over* 
	- Do not cut off search at non-quiescent board positions (dynamic positions)
    - Example, king in danger
    - Keep searching down that path until reach quiescent (stable) nodes
- *Secondary Search*
    - Search further down selected path to ensure this is the best move


### Games of Chance

**Expectiminimax**

![[Pasted image 20250917004415.png]]

Complexity : $O(b^mn^m)$ , n --> number of chance outcomes

Next --> [[Constraints Satisfaction Problems]]