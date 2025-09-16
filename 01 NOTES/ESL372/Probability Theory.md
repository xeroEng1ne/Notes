---

---

### Rules of Probability

$p(X=x_{i}) = \sum_{j=1}^{L}p(X=x_{i}, Y=y_{j})$  -> *Sum rule of probability*
$p(X=x_{i},Y=y_{j}) = p(Y=y_{j}|X=x_{i})p(X=x_{i})$ -> *Product rule of probability*

**Bayes Theorem** : $$P(Y|X)=\frac{P(X|Y)P(Y)}{P(X)}$$ 
The denominator of Bayes Theorem comes from Total Probability
*Prior Probability* : Probability available before we observe the event
*Posterior Probability* : Probability obtained after we have observed F

____

### Probability Density

```avatar
image: Tags/Pasted image 20250818145305.png
Description: This is working
description: |-
  Let p(x) ->  probability density
  The probability that x will lie in an interval (a,b):
  $p\left( x \ \in \ (a,b) = \int_{{a}}^{b} p(x)dx \right)$

  - $p(x)\geq 0$
  - $\int_{-\infty}^{\infty} p(x)dx =1$
  - $P(z) = \int_{-\infty}^{z}  p(x)\, dx$
```


### Expectation value
Average value of some function $f(x)$ under a probability distribution p(x) is called the expectation of f(x)
$$
E[f] = \sum_{x}^{} p(x)f(x)
$$
For continuous:
$$
E[f] = \int p(x)f(x) \, dx
$$
Approximation : $E[f] \approx \frac{1}{N} \sum_{1}^{N}f(x_{n})$
*Conditional Expectation:* $E_{x}[f|y] = \sum_{x} p(x|y)f(x)$

### Variance

Variability around the expected value of f(x)
$$
var[f]=E[f(x)-E[f(x)]^2] = E[x^2]-E[x]^2
$$
### Covariance

Joint variability of two random variables
$$
cov[x,y] = E_{x,y}[(x-E[x])(y-E[y])] = E_{x,y}[xy]-E[x]E[y]
$$
### Entropy

We can understand entropy by considering a set of N identical objects that are to be divided amongst a set of bins, such that there are $n_{i}$ objects in the $i^{th}$ bin

Total number of ways of allocating N objects the bins :
	*multiplicity ->* $W = \frac{N!}{\prod n_{i}!}$ 
$$
H = \frac{1}{N}\ln W = \frac{1}{N}\left[ \ln N! - \sum_{i} \ln n_{i} ! \right]
$$
![[Pasted image 20250818210731.png]]


---

## Gaussian Distribution

$$
F(x|\mu,\sigma^2) = \frac{1}{\sigma \sqrt{2\pi }} \exp\left( -\frac{1}{2\sigma^2} (x-\mu)2\right) 
$$
Expectation under Guassian Distribution: $\mu$ 
$E[x^2] : \mu^2 + \sigma^2$ , $var[x]=\sigma_{2}$ 


## Normal Distribution

U(x|a,b) = 1/(b-a) for a < x < b, 0 otherwise
Expectation : $<x> = \frac{a+b}{2}$ , Variance : $\sigma^2 = \frac{(b-a)^2}{12}$

## Weibull Distribution

![[Pasted image 20250818223922.png]]

## Gamma and Beta Functions


*Gamma Function:*

$$
	\Gamma(z+1) = \int_{0}^{1} t^z e^{-t} \, dx = z!\ for\ non-negative\ integers 
$$
**Gamma Distribution:**
![[Pasted image 20250818224724.png]]


*Beta Function:*
$$
B(\alpha,\beta) = \int_{0}^{1}  x^{\alpha-1}(1-x)^{\beta -1}\, dx
$$
$$
B(\alpha,\beta) = \frac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}
$$
**Beta Distribution**
![[Pasted image 20250818224158.png]]

