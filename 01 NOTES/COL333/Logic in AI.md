
**Ontological Commitment** -> What kind of things exist in the word, according to a particular logical system or knowledge representation
- *"What entities am I assuming exist in my model of the world"*
For example, if your AI uses predicates like Human(x) or Loves(x, y), your ontology assumes the existence of humans and love relationships as entities that can be reasoned about.

**Epistemological Commitment** -> What an agent knows or believes about the world, given it's knowledge representation.
- *"Given my representation, what can I know or infer about the world?"*
For example, given statement Human(Socrates) for all x Human(x) -> Mortal(x), then we can infer Mortal(Socrates)

## Syntax and Semantics

Semantics link symbol to the real world
Inference -> algorithmic process that produces new sentences that logically follow from known ones
Knowledge Base -> set of sentences written in logical language

# Propositional Logic

**Satisfiable** : There exists some assignment of T/F that makes the sentence true
**Unsatisfiable** : No possible assignment makes it true
**Valid** : True under all possible assignment
**Entailment (|=)** : One sentence logically follows from another (if first true second must be true)
- ex: from p -> q and p we can entail q

**Entailment** : A set of sentences S entails a sentence S' (S |= S') if in every interpretation where all sentences in S are true, S' is also true
--- WHAT CONCLUSIONS LOGICALLY FOLLOW FROM KB ---

**Soundness** : A proof system is sound if every sentence it proves is actually entailed by the premise. It never proves something that isn't logically guaranteed
--- NO FALSE POSITIVES ---

*MODUS PONENS* : if p->q and p then infer q
This rule is `sound` meaning any conclusion derived using it is guaranteed to be true if the premises are true ==> `Forward Chaining`

`Backward Chaining` : start from the query and go backwards

*Horn Clause* -> At most one positive literal per clause
- If KB has only Horn clauses and query is a single literal,
    - Forward chaining is complete
    - Runs linear in the size of the KB

Conjuctive Normal Form (CNF) is conjunction of cluases, each clause a disjunction of literals

### Resolution (proof by contradiction)

![[Pasted image 20251013220949.png]]

*Correctness* : If S1 |- S2 then S1 |= S2
*Refutation Completeness* : If S is Unsatisfiable then S |- () --> Empty Clause

![[Pasted image 20251013220836.png]]

Search in Resolution:
```python
Convert the database into clausal form Dc
Negate the goal first, and then convert it into clausal form Dg
Let D = Dc + Dg
loop:
	select a pair of clauses c1 and c2 from D
	resolve c1 and c2 to get c12
	if c12=={} return success
	D = D + c12
	
return failure
```


# SAT: Model Finding

Find assignments to variables that makes a formula true

1. Make some observations O
2. Initialize the assumption set A to assert that all components are working properly
3. Check if the KB, A, O together are inconsistent
4. If so, delete propositions from A until consistency is restored (cannot deduce false). The deleted propositions are a diagnosis

*Complexity* : If F is Horn, then each consistency test takes linear time -> unit propagation is complete for Horn clauses

Single fault => $O(n^2)$ , Double fault => $O(n^3)$

## DPLL (Enumeration of Partial Models)

David, Putnam, Loveland, Longman

*Version 1*
```python
dpll_1(pa):
	if pa makes F False return False
	if pa makes F True return True
	choose P in F
	if (dpll_1(pa union {P=0})) return true;
	return dpll_1(pa union {P=1})
```

![[Pasted image 20251013234354.png]]


**Improving DPLL**
If literal L1 is true, then clause (L1 v L2 v ...) is true
If clause C1 is true. then C1 and C2 and C3 and ... has the same value as C2 and C3 and ...
-> Can delete clauses containing true literals
-> Can shortned clauses containing false literals
-> Empty clause means false

*Version 2*
```python
dpll_2(F,literal):
	remove clauses containing literal
	if (F contains no clauses) return True
	shorten clauses containing ~literal
	if (F contains empty clause) return False
	choose V in F
	if (dpll_2(F,~V)) return True
	return (dpll_2(F,V))
```

