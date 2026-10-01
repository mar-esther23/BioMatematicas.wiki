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

$$|x| = \begin{cases}
-x & x<0 \\
x & x \geq 0
\end{cases}$$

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

# Function transformation (Transformación de funciones)
**Vertical and Horizontal Shifts** Suppose $c>0$:
* $y=f(x)+c$, shift c units upward $\uparrow$
* $y=f(x)-c$, shift c units downward $\downarrow$
* $y=f(x+c)$, shift c units left $\leftarrow$
* $y=f(x-c)$, shift c units right $\rightarrow$

**Vertical and Horizontal Stretching and Reflecting** Suppose $c>1$:
* $y=c\cdot f(x)$, stretch vertically c by a factor of c
* $y=\frac{1}{c}\cdot f(x)$, shrink vertically c by a factor of c
* $y=f(c\cdot x)$, stretch horizontally c by a factor of c
* $y=f(\frac{x}{c})$, shrink horizontally c by a factor of c
* $y=-f(x)$, reflect on x-axis
* $y=f(-x)$, reflect on y-axis

<img width="796" height="312" alt="TransformacionFuncionesA" src="https://github.com/user-attachments/assets/f06472a4-dad9-4ca5-8710-d5d41615e276" />

## Composite functions
Given two functions $f$ and $g$, the composite function $f\circ g$is defined by:
$(f\circ g)(x) = f( g(x) )$
is defined whenever both $f(x)$ and $f( g(x) )$ are defined.

#ToDo Example 1.7

## Inverse functions
An **inverse function** reverses the operation of an original function. If a function $f$ maps an input $x$ to an output $y$, its inverse $f^{-1}$ maps $y$ back to $x$.

> Let $f$ be a function with domain $A$ and range $B$. The inverse function $f^{-1}$ exists if and only if $f$ is bijective (one-to-one and onto). It is defined by: $f^{-1}(y) = x \iff f(x) = y$
* Composition Identity: $f(f^{-1}(x)) = x$ and $f^{-1}(f(x)) = x$.
* Domain and Range Swap
* Graphical Symmetry: The graph of $f^{-1}$ is a reflection of the graph of $f$ across the line $y = x$.
* Horizontal Line Test to have an inverse.

<img width="204" height="179" alt="image" src="https://github.com/user-attachments/assets/f279c315-c427-4300-adfc-53d290f14ba9" />


**How to Find the Inverse Function of a One-to-One Function $f$**
1. Write $y=f(c)$
2. Solve for $X$ in terms of $y$
3. Interchange $x$ and $y$


# Laws of Exponents
Exponential functions of the form $f(x)=b^x$. Assume $a$ and $b$ are non-zero real numbers, and $x$ and $y$ are real numbers.

* **Product Rule:** $a^x \cdot a^y = a^{x+y}$
* **Quotient Rule:** $\frac{a^x}{a^y} = a^{x-y}$
* **Power of a Power Rule:** $(a^x)^y = a^{x \cdot y}$
* **Power of a Product Rule:** $(ab)^x = a^x \cdot b^x$
* **Power of a Quotient Rule:** $\left(\frac{a}{b}\right)^x = \frac{a^x}{b^x}$
* **Zero Exponent Rule:** $a^0 = 1$
* **Negative Exponent Rule:** $a^{-x} = \frac{1}{a^x}$
* **Fractional Exponent Rule:** $a^{\frac{m}{n}} = \sqrt[n]{a^m}$



<img width="398" height="271" alt="image" src="https://github.com/user-attachments/assets/24879d5a-0f85-47f4-b346-2f4077714ab8" />

# Laws of Logarithms
Functions of the form of the form $f(x)=\log_b x$.
Invers of exponential functions.
Assume $b, c, M$, and $N$ are positive real numbers, where $b \neq 1$ and $c \neq 1$. Let $k$ be any real number.

* **Product Rule:** $\log_b(M \cdot N) = \log_b(M) + \log_b(N)$
* **Quotient Rule:** $\log_b\left(\frac{M}{N}\right) = \log_b(M) - \log_b(N)$
* **Power Rule:** $\log_b(M^k) = k \cdot \log_b(M)$
* **Change of Base Formula:** $\log_b(M) = \frac{\log_c(M)}{\log_c(b)}$
* **Identity Rule:** $\log_b(b) = 1$
* **Zero Rule:** $\log_b(1) = 0$
* **Exponent Logarithm Inverse Property:** $b^{\log_b(x)} = x$ (for $x > 0$)
* **Logarithm Exponent Inverse Property:** $\log_b(b^x) = x$

Special notation:
* **Base ten logarithms** $$\log_ex=\log x$$
* **Natural logarithms** $$\log_ex=\ln x$$
#Todo $e$ number

Special plots: plot and

* If the **scatter** plot of the data lies, then a  is appropriate.
* If the **semilog** plot of the data lies approximately on a line, then an exponential model is appropriate.
■ If the log-log plot of the data lies approximately on a line, then a power model
is appropriate.

* **Scatter**, normal x and y axes are used to see if data points are a **linear** model $f(x)=mx+b$.
* **Semi-log**, one of axis is in log scale, used to see if data points are an **exponential** function$f(x)=k b^x$. Plot points $(x,\log y)$.
* **Log-log** two axis in log scale, used to see if data points are an **power** function $f(x)=kx^p$. Plot points $(\log x,\log y)$.


# Sequences
A sequence can be thought of as a list of numbers written in a definite order.
If the __n__th term depends on a term that precede it it is **Recursive**
* Fibonacci: $F_1=1$, $F_2=1$, $F_n=F_{n-1}+F_{n-2}$ for $n\geq 3$: 1, 1, 2, 3, 5, 8, 13, 21, 34, 55...
