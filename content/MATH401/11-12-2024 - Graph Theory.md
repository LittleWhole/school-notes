Recall from [[11-12-2024 - Graph Theory]]:
$$
G=(\underbrace{ V }_{ vertices },\underbrace{ E }_{ edges })
$$
$$
(i,j) \in E
$$
means $\exists$ edge between $i$ & $j$.
$\mathbf{A}=$ adjacency matrix 
$\mathbf{D} =$ degree
$\mathbf{L} = \mathbf{D}-\mathbf{A} =$ Laplacian matrix
Fact: eigenvalues of $\mathbf{L}$ are nonnegative.
- Moreover, if we order the eigenvalues $\lambda_{1} \leq \dots \leq \lambda_{n}$, then
- $\lambda_{1} = 0$ and
- $\lambda_{2}, \lambda_{3}, \dots, \lambda_{n} > 0$
- $|\bar{\mathbf{v}}_{i}|^2=1$
- $\bar{\mathbf{v}}_{1} = \begin{bmatrix}1 \\ \vdots \\ 1\end{bmatrix} \frac{1}{\sqrt{ n }}$ because sum of elements in each row of $\mathbf{L}$ is 0.
- $\bar{\mathbf{v}}_{2}$ is called Fiedler vector
- $\bar{\mathbf{v}}_{2}, \bar{\mathbf{v}}_{3}, \dots, \bar{\mathbf{v}}_{n}$ all have sum of entries = 0 because $\begin{bmatrix}\bar{\mathbf{v}}_{1} | \bar{\mathbf{v}}_{2} | \dots | \bar{\mathbf{v}}_{n}\end{bmatrix}$ is precisely the matrix that diagonalizes $\mathbf{L}$. $\begin{bmatrix}\bar{\mathbf{v}}_{1} | \bar{\mathbf{v}}_{2} | \dots | \bar{\mathbf{v}}_{n}\end{bmatrix}\begin{bmatrix}\lambda_{1} \dots \\ \dots \lambda_{n}\end{bmatrix}\begin{bmatrix}\bar{\mathbf{v}}_{1} | \bar{\mathbf{v}}_{2} | \dots | \bar{\mathbf{v}}_{n}\end{bmatrix}^T=\mathbf{L}$, i.e. $\begin{bmatrix}\bar{\mathbf{v}}_{1} | \bar{\mathbf{v}}_{2} | \dots | \bar{\mathbf{v}}_{n}\end{bmatrix}$ is orthogonal.
- $\bar{\mathbf{v}}_{i} \perp \bar{\mathbf{v}}_{j},\forall i \neq j$; $\bar{\mathbf{v}}_{2} \perp \bar{\mathbf{v}}_{1}$, i.e. $\bar{\mathbf{v}}_{2} \cdot \bar{\mathbf{v}}_{1} = 0$.

## Main Theorem (12.4.8.1)
The $\bar{\mathbf{v}}_{2}$ is a solution of the optimization problem:
$$
\min_{(i,j) \in E} \sum(x_{i}-x_{j})^2
$$
under the constraints (\*)
$$
\sum_{i=1}^{n}\mathbf{x}_{i}=0
$$
and (\*\*)
$$
\sum_{i=1}^{n}\mathbf{x}_{i}^2=n
$$
## Ideas
### Idea #1
The constraint (\*) means
$$
\mathbf{x} \in \mathrm{span}\{\bar{\mathbf{v}}_{2}, \bar{\mathbf{v}}_{3}, \dots , \bar{\mathbf{v}}_{n}\}
$$
rewritten as $x \perp \bar{\mathbf{v}}_{1}$, means x is in 
![[Drawing 2024-11-12 14.22.24.excalidraw.svg]]

Implies
$$
\mathbf{x}=\sum_{i=2}^n w_{i}\bar{\mathbf{v}}_{i}
$$
(uniquely).
($\exists w_{2}, \dots, w_{n} \in \mathbb{R}$ determined uniquely.)

Translate our optimization problem in terms of the parameters $w_{2},\dots,w_{n}$:
(\*) disappears
(\*\*)? $|\mathbf{x}|^2=n=(\sum_{i=2}^n w_{i}\bar{\mathbf{v}}_{i})\cdot(\sum_{j=2}^n w_{j}\bar{\mathbf{v}}_{j})=\sum_{i=2}^n w_{i}^2$, since $\bar{\mathbf{v}}_{i}$ and $\bar{\mathbf{v}}_{j}$ are orthogonal.

Remains to rewrite the objective function in terms of $w_{i}$s.
$$
\sum_{(i,j)\in E}(x_{i}-x_{j})^2=\mathbf{x}^T\mathbf{L}\mathbf{x}=\left( \sum_{i=2}^n w_{i}\bar{\mathbf{v}}_{i} \right)^T \mathbf{L} \left( \sum_{j=2}^n w_{j}\bar{\mathbf{v}}_{j} \right)
$$
$$
=\sum_{i,j=2}^n w_{i}w_{j}\bar{\mathbf{v}}_{i}^T\mathbf{L}\bar{\mathbf{v}}_{j}=\sum_{i,j=2}^n w_{i}w_{j}\bar{\mathbf{v}}_{i}^T\lambda_{j}\bar{\mathbf{v}}_{j}=\sum_{i=2}^n
w_{i}^2\lambda_{i} \cancel{|\bar{\mathbf{v}}_{i}|^2}
$$

### Reformatted Optimization Problem
Minimize
$$
\sum_{i=2}^n
w_{i}^2\lambda_{i}
$$
under the constraint
$$
\sum_{i=2}^n
w_{i}^2 =n
$$
<u>Intuition:</u> minimizer will be $\mathbf{x}=w_{2}\bar{\mathbf{v}}_{2}=\sqrt{ n }\bar{\mathbf{v}}_{2}$.

## Rigorous Derivation
$$
w_{2}^2=n-w_{3}^2-\dots-w_{n}^2
$$
$$
\sum_{i=2}^n
w_{i}^2\lambda_{i} = w_{2}^2\lambda_{2}+\sum_{i=3}^nw_{i}^2\lambda_{i}
$$
$$
= (n-w_{3}^2-\dots-w_{n}^2)\lambda_{2}+\sum_{i=3}^nw_{i}^2\lambda_{i}
$$
$$
=n\lambda_{2}+\sum_{i=3}^nw_{i}^2(\lambda_{i}-\lambda_{2})
$$
Objective function $\geq n\lambda_{2}>n\lambda_{2}$ when at least one $w_{i}^2>0, i\geq_{3}$
=> choose $w_{3}=w_{4}=\dots=w_{n}=0$ will minimize the objective function so that
$$
\mathbf{x}=w_{2}\bar{\mathbf{v}}_{2}
$$
and
$$
w_{2}=\sqrt{ n }
$$
## Final Thoughts
$$
\sum_{(i,j)\in E} (x_{i}-x_{j})^2=\sum_{(i,j)\in E}x_{i}^2+x_{j}^2 -2\sum_{(i,j)\in E} x_{i}x_{j}
$$
$$
\mathbf{x}^T\mathbf{L}\mathbf{x}=\mathbf{x}^T(\mathbf{D}-\mathbf{A})\mathbf{x}=\mathbf{x}^T\mathbf{D}\mathbf{x}-\mathbf{x}^T\mathbf{A}\mathbf{x}=\sum_{i=1}^{n}d_{ii}\mathbf{x}_{i}^2-2\sum_{(i,j)\in E} x_{i}x_{j}
$$
