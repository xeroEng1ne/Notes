
Keeping only one node in memory is an extreme reaction 

```python
initialize k randomly selected states
determine all succ of k states
if any succ is goal -> finished
else 
	select k best from succ and repeat
```

**NOT** same as k random-start searches run in parallel
*Problem* : quite often all k states end up on same local hill

***Idea:*** -> Stochastic beam search
- choose k succ randomly *biased* towards good ones
This is close analogy to natural selection

and we can model this behaviour in our seach.
Read [[Genetic Algorithms]]
