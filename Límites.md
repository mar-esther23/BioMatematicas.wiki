
# Limits of sequences
What happens to the terms of the sequence when $n$ becomes large?
A sequence ${a_n}$ has the limit $L$ and we write
$\lim _{n\to +|- \infty} a_n = L$
if we can make the terms $a_n$ as close to $L$ as we like by taking $n$ sufficiently large.
If $\lim _{n\to \infty} a_n$ exists, we say the sequence **converges**. Otherwise, we say the sequence **diverges**.

## Geometric sequence
A **geometric sequence** is an ordered list of numbers where each term after the first is obtained by multiplying the previous term by a fixed, non-zero constant.  It is related to the iterated exponential model
$$a_n = a_{n-1} r= = a_1 r^{n-1}$$
where $a_1...a_n$ are the terms of the sequence and $r$ is the common ratio.

* Finite sum ($S_n$) of the first $n$ terms (for $r \neq 1$): $S_n=a_1\dfrac{1-r^n}{1-r}$
* Infinite sum ($S_\infty$) of an infinite series, which converges if and only if $|r|<1$: $S_\infty=\dfrac{a_1}{1-r}$. If $|r|\ge1$, the series diverges.


# Limits of functions at infinity
* **Infinite limits at infinity** $\lim _{x\to +|-\infty} f(x) = +|-\infty$
* **Horizontal asymptote**: $\lim _{x\to \infty} f(x) = L$ or $\lim _{x\to -\infty} f(x) = L$
* **Power functions** $\lim _{x\to -\infty} \frac{1}{x^p} = 0$
* **Exponential functions** $\lim _{x\to -\infty} e^x = 0$

<img width="213" height="256" alt="image" src="https://github.com/user-attachments/assets/be7c9f51-67b1-4068-a0f4-c9c61d291234" />
<img width="182" height="233" alt="image" src="https://github.com/user-attachments/assets/207285f9-0b68-496c-8c18-3ff167e89cc5" />

## The Monod Growth Function
Developed by Jacques Monod in 1930s-40s for the growth of __E. coli__ with a single nutrient.  
$$R(N)=\dfrac{SN}{c+N}$$  
where $R$ reproduction rate, $N$ concentration of the nutrient, $S$ saturation of the nutrient,  c is a positive constant.
Related to enzyme reactions is the Michaelis-Menten function.

<details>
<summary>Monod function at infinity converges to horizontal asymptote $R=S$</summary>
$$\lim_{N\to\infty}R(N) =\lim_{N\to\infty} \dfrac{SN}{c+N}$$
$$=\lim_{N\to\infty} \dfrac{\frac{SN}{N}}{\frac{c+N}{N}}$$
$$=\lim_{N\to\infty} \dfrac{S}{\frac{c}{N}+1}$$
$$=\dfrac{S} {c\lim_{N\to\infty}\frac{1}{N}+1}$$
$$=\dfrac{S}{c\cdot 0+1} = S $$
</details>


# Limits of functions at finite numbers
> Definition: Suppose $f(x)$ is defined when $x$ is near the number $a$*. Then the limit of $f(x)$, as $x$ approaches $a$, equals $L$
$$\lim_{x\to a}f(x)=L$$
if we can make the values of $f(x)$ arbitrarily close to $L$ by taking $x$ to be sufficiently close to either side of $a$ but __not equal__ to $a$.
*Defined in some open interval except possibly at $a$

* Obtain limits by numerical (table), graphical, and analytical methods.
<img width="215" height="222" alt="image" src="https://github.com/user-attachments/assets/7153bc62-8322-4ba9-9125-36c587fd0f45" />
* Instantaneous velocity is a limit.

## One-sided limits
Eevaluate the behavior of a function $f(x)$ as the variable approaches a value $a$ from only one direction on the real line.
* **Left-Hand Limit:** $\lim_{x \to a^-} f(x) = L_1$ where $x < a$.
* **Right-Hand Limit:** $\lim_{x \to a^+} f(x) = L_2$ where $x > a$.
The **two-sided limit** $\lim_{x \to a} f(x) = L$ exists if and only if both one-sided limits exist and are equal:
$$\lim_{x \to a^-} f(x) = \lim_{x \to a^+} f(x) = L$$
<img width="520" height="180" alt="image" src="https://github.com/user-attachments/assets/5aeea76a-2d56-40ce-b156-e452bea8d4e4" />


## Infinite limits
The values of $f(x)$ can be made arbitrarily large (positive | negative) by taking $x$ sufficiently close, but not equal, to $a$.
$$\lim_{x\to a} f(x) = +|- \infty$$
There is a **vertical asymptote** if the one-sided or two-sided limit tends to $+|-$ \infty.
<img width="812" height="176" alt="image" src="https://github.com/user-attachments/assets/0901e091-67a3-4dde-a46e-656f16c9cb80" />


# Algebraic methods
Let $c$ and $k$ be real constants, $n$ a positive integer, and assume the limits $\lim_{x \to a} f(x) = L$ and $\lim_{x \to a} g(x) = M$ exist.
* **Constant Law:** $\lim_{x \to a} c = c$
* **Identity Law:** $\lim_{x \to a} x = a$
* **Constant Multiple Law:** $\lim_{x \to a} [k \cdot f(x)] = k \cdot  \lim_{x \to a}f(x)$
* **Sum Law:** $\lim_{x \to a} [f(x) + g(x)] = \lim_{x \to a}f(x) + \lim_{x \to a} g(x)$
* **Difference Law:** $\lim_{x \to a} [f(x)-g(x)] = \lim_{x \to a}f(x) - \lim_{x \to a} g(x)$
* **Product Law:** $\lim_{x \to a} [f(x) \cdot g(x)] = \lim_{x \to a}f(x) \cdot \lim_{x \to a} g(x)$
* **Quotient Law:** $\lim_{x \to a} \dfrac{f(x)}{g(x)} = \dfrac{\lim_{x \to a}f(x)}{\lim_{x \to a} g(x)}$, if $\lim_{x \to a} g(x) \neq 0$
* **Power Law:** $\lim_{x \to a} [f(x)]^n =  (\lim_{x \to a} f(x))^n$
* **Root Law:** $\lim_{x \to a} \sqrt[n]{f(x)} = \sqrt[n]{ \lim_{x \to a}f(x)}$ (if $n$ is even, assume $L > 0$)
* **Direct Substitution** if $f(x)$ is a polynomial or rational and $a$ is in it's domain $\lim_{x \to a} [f(x)] = f(a)$
* **Composite Function Law:** If $g$ is continuous at $\lim_{x \to a}f(x)$, then $\lim_{x \to a} g(f(x)) = g(\lim_{x \to a}f(x))$
* If $f(x)=g(x)$ when $xneqa$, then $\lim_{x \to a} f(x)=\lim_{x \to a} g(x)$, provided the limits exist.
* If $f(x)\leq g(x)$ when $x$ is near $a$  and the limits of f and t both exist as x approaches a, then $\lim_{x \to a} f(x)\leq\lim_{x \to a} g(x)$
* **Squeeze Theorem**: If $g(x) \le f(x) \le h(x)$ near $a$ (except possibly at $a$) and $\lim_{x \to a} g(x) = \lim_{x \to a} h(x) = L$, then $\lim_{x \to a} f(x) = L$
<img width="235" height="152" alt="image" src="https://github.com/user-attachments/assets/341bdecb-b2b6-4d17-8aaf-7679579916ba" />


# Continuity

A function $f$ is **continuous at a number $a$** if $\lim_{x \to a} f(x) = f(a)$.

A function $f$ is **continuous from the right** at a number $a$ if:
$$\lim_{x \to a^+} f(x) = f(a)$$

A function $f$ is **continuous from the left** at a number $a$ if:
$$\lim_{x \to a^-} f(x) = f(a)$$

A function $f$ is **continuous on an interval** if it is continuous at every number in the interval. 

If $f$ and $g$ are continuous at $a$, and $c$ is a constant, then the following functions are also continuous at $a$: $f + g$, $f - g$, $c \cdot f$, $f \cdot g$, $\frac{f}{g}$, provided $g(a) \neq 0$

The following types of functions are continuous at every number in their domains: polynomials, rational, power and root, trigonometric ($\sin$ and $\cos$), exponential, logarithmic.

If $f$ is continuous at $b$ and $\lim_{x \to a} g(x) = b$, then:
$\lim_{x \to a} f(g(x)) = f(b)$$ or $\lim_{x \to a} f(g(x)) = f\left(\lim_{x \to a} g(x)\right)$

If $g$ is continuous at $a$ and $f$ is continuous at $g(a)$, then the composite function $f \circ g$, defined by $(f \circ g)(x) = f(g(x))$, is continuous at $a$.

## Theorem: The Intermediate Value Theorem

Suppose that $f$ is continuous on the closed interval $[a, b]$, and let $N$ be any number strictly between $f(a)$ and $f(b)$, where $f(a) \neq f(b)$.
Then there exists at least one number $c$ in $(a, b)$ such that:
$$f(c) = N$$