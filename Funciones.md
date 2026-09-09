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

$$m=\dfrac{\sum(x_i-\overline{x})\sum(y_i-\overline{y})}{\sum(x_i-\overline{x})^2}$$
and
$$b=\overline{y}-m\dot \overline{x}$$


$$m = \dfrac{n\sum(x_n y_n)-\sum x_n \sum y_n}{n \sum x_n^2 - (\sum x_n)^2}$$
$$c = \dfrac{\sum y_n-m \sum x_n}{n}$$
The residual is given by
$$e_n=y_{observed}-y_{predicted}$$





