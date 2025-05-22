$$
f(\vec{x})=a_{1}f_{1}(\vec{x})+a_{2}f_{2}(\vec{x})+\dots+a_{k}f_{k}(\vec{x})
$$
$$
(\vec{x}_{1},\vec{y}_{1}),\dots,(\vec{x}_{m}, \vec{y}_{m})
$$
Find best fit
$$
\underbrace{ \left[f_{j}(\vec{x}_{i})\right] }_{ \mathbf{A}_{m \times k} }\underbrace{ \begin{bmatrix}
a_{1} \\
\vdots \\
a_{k}
\end{bmatrix} }_{ \hat{x}_{k \times 1} }=\underbrace{ \begin{bmatrix}
y_{1} \\
\vdots \\
y_{k}
\end{bmatrix} }_{ \vec{b}_{m \times 1} }
$$
$$
\begin{align}
\mathbf{A}\hat{\mathbf{x}}=\vec{\mathbf{b}} \\
\mathbf{A}^T\mathbf{A}\hat{\mathbf{x}}=\mathbf{A}^T\vec{\mathbf{b}} \\
\lVert \mathbf{A}\hat{\mathbf{x}}-\vec{\mathbf{b}} \rVert\text{ Minimum possible error} \\
\hat{\mathbf{x}}=(\mathbf{A}^T\mathbf{A})^{-1}\mathbf{A}^T\vec{\mathbf{b}} 
\end{align}
$$
Do Gaussian elimination of $\mathbf{A}$ to go to RREF if not invertible

Since these are high-rank matrices, inverting them is very very hard - so it's useful to have techniques to efficiently compute these things
"pseudo-inverse" problems - low-rank approximation of inverse - SVD turns out to be very good at solving these problems, by taking the top few singular values
* If you just invert that part, you get a pseudo-inverse which is a good enough approximation
