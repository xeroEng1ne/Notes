
In [[Uninformed Search]] and [[Informed Search]] the path to goal was the solution but sometimes path is irrevalent to the problem and hence *state* is the solution

- We are gonna search in solution space, and each search node would be a solution (can be a good solution or a bad solution)

#### Satisfaction vs. Optimization

**Goal satisfaction:** reach the goal node constraint satisfaction
**Optimization:** optimize constraint optimization

Both of these problems are in the same complexity class

Satisfaction --> Optimization : Maximize the #'constraints satisfied
Optimization --> Satisfaction : Set a bound on objective function 


- Local search keep track of single current state and move only to neighbouring states, *ignoring paths*
- Advantage: use very little memory and can often find reasonable solns in large or infinite state spaces

*Pure optimization Problems*: 
- All states have an objective function
- Goal is to find state with max(or min) objective value
- Does not quite fit into path-cost/goal-state formulation
- Local search can do quite well on these problems

### N-queens Problem

It's a satisfaction problem but we have to formulate it into an optimization problem

Constraint : Number of pairs of queens that attack each other
Max : NC2 and min: 0 there we need to minimize attacks

>[!info] Here we are searching in the solution space as states, not like partitial states as before

*Neighbourhood function*: 2 States in the neighbourhood of each other are relatively similar solutions
For example: Position of N-1 queens stay the same except one

**Trivial Algorithms**: (asymptotically complete)
- Random Sampling - Generate a state randomly
- Random Walk - Randomly pick a neighbour of the current state

The main algorithmic idea we use id [[Hill Climbing Search]]
