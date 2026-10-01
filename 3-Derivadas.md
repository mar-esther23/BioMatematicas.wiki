$$f'(x)=y'=\frac{dy}{df}=\frac{df}{dx}=\frac{d}{dx}f(x)=Df(x)=D_x f(x)$$

# Derivate

$$f'(x)=\lim_{h\to 0} \dfrac{f(x+h)-f(x)}{h}$$

- Derivate **at a number**, denoted by $f'(a)$ is $f'(a)=\lim_{h\to0}\dfrac{f(a+h)-f(a)}{h}$ if this limit exists.
- The **tangent line** to $y=f(x)$ at (a,f(a)) is the line through (a,f(a)) whose slope is equal to $f'(a)$, the derivative of $f$ at $a$.
- **Instantaneous rate of change** $=\lim_{\Delta \to x \frac{\Delta y}{\Delta x} = \lim \frac{f(x_2)-f(x_1)}{x_2-x_1} }$
- Graph: get the rate of change

# Differentiable
A function $f$ is differentiable at a if $f'(a)$ exists. It is differentiable on an open interval $(a,b)$ [or $(a,\infty)$ or $(-\infty,a)$ or $(-\infty,\infty)$] if it is differentiable at every number in the interval. 
- If $f$ is differentiable at $a$, then $f$ is continuous at $a$. The converse is false; that is, there are functions that are continuous but not differentiable.

## Higher Derivatives
$$(f')=f''=\frac{d}{dx}(\frac{dy}{dx})=\frac{d^y}{dx^2}$$
$$y^{(n)}=f^{(n)}=\dfrac{d^ny}{dx^n}$$

# Basic Differentiation Rules

## Fundamental Rules
* **Derivative of a Constant Function** $$\frac{d}{dx}[c] = 0$$
* **Derivative of the Identity Function** $$\frac{d}{dx}[x] = 1$$
* **The Power Rule** (for any real number $n$) $$\frac{d}{dx}[x^n] = n x^{n-1}$$
* **The Constant Multiple Rule** (where $c$ is a constant) $$\frac{d}{dx}[c \cdot f(x)] = c \frac{d}{dx}[f(x)]$$
* **The Sum Rule** $$\frac{d}{dx}[f(x) + g(x)] = \frac{d}{dx}[f(x)] + \frac{d}{dx}[g(x)]$$
* **The Difference Rule** $$\frac{d}{dx}[f(x) - g(x)] = \frac{d}{dx}[f(x)] - \frac{d}{dx}[g(x)]$$

## Exponential and Logarithmic Functions
* **Natural Exponential Function** $$\frac{d}{dx}[e^x] = e^x$$
* **General Exponential Function** ($a > 0, a \neq 1$) $$\frac{d}{dx}[a^x] = a^x \ln(a)$$
* **Natural Logarithmic Function** ($x > 0$) $$\frac{d}{dx}[\ln(x)] = \frac{1}{x}$$
* **General Logarithmic Function** ($a > 0, a \neq 1, x > 0$) $$\frac{d}{dx}[\log_a(x)] = \frac{1}{x \ln(a)}$$

## Trigonometric Derivatives
* **Sine** $$\frac{d}{dx}[\sin(x)] = \cos(x)$$
* **Cosine** $$\frac{d}{dx}[\cos(x)] = -\sin(x)$$
* **Tangent** $$\frac{d}{dx}[\tan(x)] = \sec^2(x)$$

## Advanced Differentiation Rules
* **Product Rule** $$\frac{d}{dx}[f(x) g(x)] = f'(x)g(x) + f(x)g'(x)$$
* **Quotient Rule** $$\frac{d}{dx}\left[\frac{f(x)}{g(x)}\right] = \frac{f'(x)g(x) - f(x)g'(x)}{[g(x)]^2}, \quad g(x) \neq 0$$
* **Chain Rule** $$\frac{d}{dx}[f(g(x))] = f'(g(x)) \cdot g'(x)$$ or $$\frac{dy}{dx}=\frac{dy}{du}\frac{du}{dx}$$

<img width="555" height="183" alt="image" src="https://github.com/user-attachments/assets/0ecebde2-3800-4e8d-9101-3e541348ad31" />

## Implicit differentiation
Some functions are defined implicitly by a relation between x and y, for example $6xy=x^3+y^3$.  
Implicit differentiation consists on differentiating both sides of the equation regarding $x$ and then solving the resulting equation for $y'$.

$$\dfrac{d}{dx}(x^3+y^3)=\dfrac{d}{dx}(6xy)$$  
$$3x^2+3y^2y'=6xy'+6y$$
$$y'=\dfrac{2y-x^2}{y^2-2x}$$


# Applications
## Maximum and minimum
- absolute maximum value of $f$ on $D$ if $f(c)\ge f(x)$ for all $x$ in $D$.
- absolute minimum value of $f$ on $D$ if $f(c)\le f(x)$ for all $x$ in $D$.
- local maximum value of $f$ if  $f(c)\ge f(x)$ when $x$ is near $c$.
- local minimum value of $f$ if  $f(c)\le f(x)$ when $x$ is near $c$
- **Extreme Value Theorem** If $f$ is continuous on a closed interval $[a,b]$, then $f$ attains an absolute maximum value $f(c)$ and an absolute minimum value $f(d)$ at some numbers $c$ and $d$ in $[a,b]$.
- **Fermat's Theorem** If $f$ has a local maximum or minimum at $c$, and if $f'(c)$ exists, then $f'(c)=0$.
- A **critical number** of a function $f$ is a number $c$ in the domain of f such that either $f'(c)=0$ or $f'(c)$ does not exist.

## Shape of a graph
- **Mean Value Theorem** If $f$ is a differentiable function on the interval $[a,b]$, then there exists a number $c$ between $a$ and $b$ such that $f'(c)=\dfrac{f(b)-f(a)}{b-a}$
- If $f'(x)>0$ on an interval, then $f$ is increasing on that interval.
- If $f'(x)<0$ on an interval, then $f$ is decreasing on that interval.

- **First Derivative Test** Suppose that $c$ is a critical number of a continuous function $f$.
    - If $f'$ changes from positive to negative at $c$, then $f$ has a local maximum at $c$.
    - If $f'$ changes from negative to positive at $c$, then $f$ has a local minimum at $c$.
    - If $f'$ does not change sign at $c$, then $f$ has no local maximum or minimum at $c$.

- **Concavity Test**
    - If $f''(x)>0$ for all $x$ in $I$, then the graph of $f$ is concave upward on $I$.
    - If $f''(x)c0$ for all $x$ in $I$, then the graph of $f$ is concave downward on $I$.

- **The Second Derivative Test** Suppose $f''$ is continuous near $c$.
    - If $f'(c)=0$ and $f''(c)>0$, then $f$ has a local minimum at $c$.
    - If $f'(c)=0$ and $f''(c)<0$, then $f$ has a local maximum at $c$.

# L'Hospital's Rule:
- Indeterminate form: $\frac{\pm\infty}{\pm\infty}$ or $\frac{0}{0}$ or $0\times \infty$
$$\lim_{x\to c}\frac{f(x)}{g(x)}=\lim_{x\to c}\frac{f'(x)}{g'(x)}$$
- Compare rate of change between two functions
    - $f(x)$ approaches infinity more quickly than $g(x)$ if $$\lim_{x\to \infty}\frac{f(x)}{g(x)}=\infty$
    - $f(x)$ approaches infinity more slowly than $g(x)$ if $$\lim_{x\to \infty}\frac{f(x)}{g(x)}=0$
- Indeterminate products $fg=\frac{f}{1/g}$
- Indeterminate differences $f-g=[f(x)-g(x)]$

# Optimization problems
Minimize or maximize function

Steps:
1. Understand the Problem 
2. Draw a Diagram 
3. Introduce Notation
4. Create functions or equations
5. Express in function of target parameter and get domain
6. Find the absolute maximum or minimum value of f

# Antiderivatives
A function $F$ is called an antiderivative of $f$ on an interval $I$ if $F'(x)=f(x)$ for all $x$ in $I$.
- The general antiderivative of $f$ on $I$ is $F(x)+C$, where $C$ is an arbitrary constant.