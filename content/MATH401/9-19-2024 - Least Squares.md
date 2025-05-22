Goal: "solve" $\mathbf{A}\vec{\mathbf{x}}=\vec{\mathbf{b}}$ even when there is no solution
- $\mathbf{A}$ is not invertible, but not even $\vec{\mathbf{b}} \in \mathrm{col}(\mathbf{A})$
$\mathbf{A}$ is $m \times n$, meaning it takes something from $\mathbb{R}^n$ and sends it to $\mathbb{R}^m$

The "least squares solution" is defined as $\hat{x} \in \mathbb{R}^n$ such that
$$
|\mathbf{A}\hat{\mathbf{x}}-\vec{\mathbf{b}}| \leq |\mathbf{A}\hat{\mathbf{x}}-\vec{\mathbf{b}}|, \forall x\in\mathbb{R}^n
$$
Last time: considered this as an optimiation problem, in other wrods
$$
\begin{align*}
f(x):= |\mathbf{A}\vec{\mathbf{x}}-\vec{\mathbf{b}}|^2=(\mathbf{A}\vec{\mathbf{x}}-\vec{b})^T(\mathbf{A}\vec{\mathbf{x}}-\vec{\mathbf{b}})\\
= \vec{\mathbf{x}}^T\mathbf{A}^T\mathbf{A}\vec{\mathbf{x}}+\vec{\mathbf{b}}^T\vec{\mathbf{b}}-\vec{\mathbf{b}}^T\mathbf{A}\vec{\mathbf{x}}-\vec{\mathbf{x}}^T\mathbf{A}^T\vec{\mathbf{b}} \\
= \vec{\mathbf{x}}^T\mathbf{B}\vec{\mathbf{x}}+\vec{\mathbf{b}}^T\vec{\mathbf{b}}-2\vec{\mathbf{b}}^T\mathbf{A}^T
\end{align*}
$$
Seek: critical point of $f$ that is a global minimum

Notation: $\mathbf{B}:=\mathbf{A}^T\mathbf{A}$
Theorem: any critical of f is a global mimimum.
Idea: a critical point will be a local minimum if
$$
\vec{\nabla}^2f=\mathrm{Hess}(f)=\mathbf H_f= \begin{bmatrix}
  \dfrac{\partial^2 f}{\partial x_1^2} & \dfrac{\partial^2 f}{\partial x_1\,\partial x_2} & \cdots & \dfrac{\partial^2 f}{\partial x_1\,\partial x_n} \\[2.2ex]
  \dfrac{\partial^2 f}{\partial x_2\,\partial x_1} & \dfrac{\partial^2 f}{\partial x_2^2} & \cdots & \dfrac{\partial^2 f}{\partial x_2\,\partial x_n} \\[2.2ex]
  \vdots & \vdots & \ddots & \vdots \\[2.2ex]
  \dfrac{\partial^2 f}{\partial x_n\,\partial x_1} & \dfrac{\partial^2 f}{\partial x_n\,\partial x_2} & \cdots & \dfrac{\partial^2 f}{\partial x_n^2}
\end{bmatrix}.
$$
at the critical point is a positive symmetric matrix.

In our case:

## Claim 1
$$
\vec{\nabla}^2f=2\mathbf{B}
$$
proof:
$$
\vec{\mathbf{x}}^T\mathbf{B}\vec{\mathbf{x}} = \sum_{i,j=1}^{n} \mathbf{B}_{ij}\vec{\mathbf{x}}_{i}\vec{\mathbf{x}}_{j}
$$
In our case any local minimum is automatically a global minimum
Why? There exists a critical point, and nothing funny on the boundary

Critical point equation:
$$
\vec{\nabla} f=\vec{\mathbf{0}}=\begin{bmatrix}
\frac{ \partial f }{ \partial x_{1} } \\
\frac{ \partial f }{ \partial x_{2} }  \\
\vdots \\
\frac{ \partial f }{ \partial x_{n} }  
\end{bmatrix}
$$
1 vector value equation or a system of n equations

$$
\vec{\nabla} f=-2\vec{\nabla}(\vec{\mathbf{b}}^T\mathbf{A}\vec{\mathbf{x}})+\vec{\nabla}(\vec{\mathbf{x}}^T\vec{\mathbf{B}}\vec{\mathbf{x}})
$$
## Claim 2
$$
\vec{\boldsymbol{\alpha}} \in \mathbb{R}^n
$$
$$
\vec{\nabla}(\vec{\boldsymbol{\alpha}}^T\vec{\mathbf{x}})=\vec{\boldsymbol{\alpha}}^T
$$
## Claim 3
$$
\sum_{i,j=1}^{n} \mathbf{B}_{ij}x_{i}x_{j}=\frac{ \partial }{ \partial x_{1} }(\mathbf{B}_{11}x_{1}x_{1}) \dots 
$$

