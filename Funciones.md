# Functions

A function $f$ is a rule that assigns to each element $x$ in a set $D$ exactly one element, called $f(x)$, in a set E.

The Vertical Line Test. A curve in the xy-plane is the graph of a function of x if and only if no vertical line intersects the curve more than once.

There are four possible ways to represent a function:
* verbally (by a description in words)
* numerically (by a table of values)
* visually (by a graph)
* algebraically (by an explicit formula)


## Piecewise Defined Functions
Functions defined by different formulas in different parts of their domains.
$$|x|={\begin{cases}-x,&{\text{if }}x<0\\+x,&{\text{if }}x\geq 0.\end{cases}}$$

## Symmetry
If a function $f$ satisfies $f(-x)=f(x)$ for every number $x$ in its domain, then $f$ is called
an even function. For instance, the function $f(x)=x^2$ is even because $f(-x)=(-x)^2=x^2=f(x)$

## Periodic Functions
A function $f$ is called periodic if there is a positive constant $T$ such that $f(x+T)=f(x)$ for all values of $x$ in the domain of $f$. The smallest value of $T$ for which this is true is called the period of $f$.

## Increasing and Decreasing Functions
A function $f$ is called increasing on an interval $I$ if $f(x_1)<f(x_2)$ whenever $x_1<x_2$ in $I$. 
It is called decreasing on $I$ if $f(x_1)>f(x_2)$ whenever $x_1<x_2$ in $I$.


# Essential functions

## Linear models
We say that $y$ is a linear function of $x$ if the graph is a line.
$$y=f(x)=mx+b$$
where $m$ is the slope and $b$ is the y-itercept.
The function grows at a constant rate

### Least squares
Best-fitting line through a set of data points by reducing the residues.
$$m
=\dfrac{\sum(x-\overline{x})\sum(y-\overline{y})}{\sum(x-\overline{x})^2}
=\dfrac{n\sum(x y)-\sum x \sum y}{n \sum x^2 - (\sum x)^2}
$$

and
$$b=\overline{y}-m \overline{x}$$

The residual is given by
$$e_i=y_{i-observed}-y_{i-predicted}$$

## Polynomials
$$P(x)=a_nx^n+a_{n-1}x^{n-1}+...a_2x^2+a_1x+a_0$$
where the degree $n$ is nonnegative integer and the coefficients are $a_0$, $a_1$,..., $a_n$.

#ToDo: how to plot

## Power Functions
$$f(x)=x^p$$

$p$ can be:
* p = n, where n is a positive integer -> polynomial
* p = 1/n, where n is a positive integer -> root
* p = -1 reciprocal function $f(x)=1/x$

#ToDo Add examples

## Rational Functios
$$f(x)=\dfrac{P(x)}{Q(x)}$$ where $P$ and $Q$ are polynomials.

## Algebraic Functions
An algebraic function is one that can be constructed using algebraic operations (such as addition, subtraction, multiplication, division, and taking roots) starting with polynomials.

## Trigonometric Functions
$\sin$, $\cos$, $\tan$

## Exponential Functions
$$f(x)=b^x$$
where the base $b$ is a positive constant

## Logarithmic Functions
$$f(x)=\log_b x$$, where the base b is a positive constant,
inverse of exponential function

