# Background
Basic probability
Basic calculus

Random variable
Expectation
Covariance
Variance

Method of Lagrange Multipliers
(constrained optimization)

# Main point
I have $r$ random variables (outcomes of tossing a dice, but can have real values) $R_{1}, \dots, R_{r}$.
$R_{i}$ represents the value of stock $i$. This value oscillates - it's random.

I have to make some decisions about which stock to purchase - need to decide how much of each stock to include in portfolio.

e.g. I want to aim for a constant income, or I want to minimize risk, etc.

How to convert this into linear equations?

Possible if our <u>model</u> is simple enough.

# Notation
$$
\begin{align}
E(R) \\
(x_{1},\dots,x_{r}) \in \mathbb{R}^r_{+} \\
R=x_{1}R_{1}+\dots+x_{r}R_{r} \text{ (portfolio)}
\end{align}
$$
$x_{i}$ represents the quantity (= percentage of stock in portfolio) of stock $i$.
$x_{1}+\dots+x_{r}=1$.
## Problem 1
Let us minimize the risk, without any concern for the gains. I don't want them to go up or down a lot - not vary too much with respect to one another.

### Covariance Matrix
Takes $R_{1},\dots,R_{r}$ and gives a symmetric matrix that has positive eigenvalues
$$
\boldsymbol{\Sigma}=\begin{bmatrix}
Var (R_{1}) & Cov(R_{i},R_{j}) & \dots \\
\vdots & \ddots & \vdots \\
\dots & \dots & Var(R_{r})
\end{bmatrix}
$$
Say $R_{1}$ and $R_{2}$ are random variables which takes values in $\{1,2,3\}$
When they are measured together, only the outcomes $(1,2),(2,3),(3,3)$ are possible.
Positive covariance because if one grows, the other one also grows.
If $(1,3),(2,1),(3,1)$, then the covariance of these values would be negative.

$$
Var(R_{i})=Cov(R_{i},R_{i})
$$
The variance is always a positive number, which is why $\boldsymbol{\Sigma}$ has positive eigenvalues.

## Risk
Risk is $Var(R)=E(R-E(R))^2$. Minimize this.
$$
Var(R)=Var\left( \sum_{i} x_{i}r_{i} \right)=\mathbf{x}^T\sum \mathbf{x}
$$
$$
\nabla_{x}\left( \mathbf{x}^T \sum \mathbf{x} \right) = \text{linear in x!}=2\sum \mathbf{x}=0
$$
(linear because $x^Tx=x\cdot x\approx x^2$)
This is not actually what we want - we want a constraint
$$
F(x)=x^T\sum x + \lambda(x_{1},\dots ,x_{r})
$$
is what we want. (Lagrange Multipliers)
$$
\begin{align}
\nabla_{x}F=0 \\
\nabla_{\lambda}F=0
\end{align}
$$
$$
2\sum x+\begin{bmatrix}
\lambda \\
\lambda \\
\lambda \\
\vdots \\
\lambda \\
0
\end{bmatrix}=\begin{bmatrix}
0 \\
0 \\
0 \\
\vdots \\
0 \\
0
\end{bmatrix}
$$

$$
x_{1}+\dots+x_{r}=1
$$
$$
\underbrace{ \left[\begin{array}{c|c}
2\sum x& 1 \\
& \vdots \\
& 1 \\
\hline \\
1\dots1 & 0
\end{array}\right] }_{ \text{this matrix} }\begin{bmatrix}
x_{1} \\
\vdots \\
x_{r} \\
\lambda
\end{bmatrix}=\begin{bmatrix}
0 \\
\vdots \\
0 \\
1
\end{bmatrix}
$$
Theorem: this is invertible. $(r+1) \times (r+1)$ matrix.

## Problem 2
Do not allow value to drop below a line, without oscillating too much.
Minimize $Var(R)$ while $x_{1},\dots,x_{r}=1$ <u>and</u> $E(R)=\mu_{0}$.
Need to know $E(R)=?$

If $E(R_{i})=\mu_{i}$ given, then $E(R)=\mu_{0}=x_{1}\mu_{1}+\dots+x_{r}\mu_{r}=\mathbf{\vec{x}}\cdot\boldsymbol{\vec{\mu}}$.

In this case everything is added one dimension because now we have
$$
F(x)=x^T\sum x + \lambda_{1}(x_{1},\dots ,x_{r})+\lambda_{2}(x_{1}\mu_{1}+\dots+x_{r}\mu_{r})
$$
and
$$
\begin{align}
\nabla_{x}F=0 \\
\nabla_{\lambda_{1}}F=0 \\
\nabla_{\lambda_2}F=0
\end{align}
$$
Constraints:
$$
\begin{align}
x_{1}+\dots+x_{r}=1 \\
x_{1}\mu_{1}+\dots+x_{r}\mu_{r}=\mu_{0}
\end{align}
$$
Then:
$$
2\sum x+\begin{bmatrix}
\lambda_{1} \\
\lambda_{1} \\
\lambda_{1} \\
\vdots \\
\lambda_{1} \\
0
\end{bmatrix}+\begin{bmatrix}
\lambda_{2}\mu_{1} \\
\lambda_{2}\mu_{2} \\
\lambda_{2}\mu_{3} \\
\vdots \\
\lambda_{2}\mu r \\
1
\end{bmatrix}=\begin{bmatrix}
0 \\
0 \\
0 \\
\vdots \\
0 \\
0
\end{bmatrix}
$$
So:
$$
\underbrace{ \left[\begin{array}{c|c}
2\sum \mathbf{x} & \mathbf{\vec{1}} & \vec{\boldsymbol{\mu}} \\
\hline
\mathbf{\vec{1}}^T & 0 & 0 \\
\hline
\vec{\boldsymbol{\mu}}^T & 0 & 0
\end{array}\right] }_{ (r+2)\times(r+2) }\begin{bmatrix}
x_{1} \\
\vdots \\
x_{r} \\
\lambda_{1} \\
\lambda_{2}
\end{bmatrix} = \begin{bmatrix}
0 \\
\vdots \\
0 \\
1 \\
\mu_{0}
\end{bmatrix}
$$
This is invertible under some natural assumption.