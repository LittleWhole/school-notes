$$
G=(\underbrace{ V }_{ \text{vertex set} },\underbrace{ E }_{ \text{edge set} })
$$
Adjacency matrix $\mathbf{A}_{ij} \in \{0,1\}$

Previously, we looked at directed graphs. Now, we will focus on graphs
Further, we will only consider simple & connected graphs

Def. simple graph means no multiple edges and no loops
Def. connected means for every $v \in V$ exists an edge passing through $v$.
This means that $\mathbf{A}_{ij} \in \{0,1\}$ and no column is $\vec{0}$.

Degree matrix $\mathbf{D}$:
$$
\mathbf{D}=\mathrm{diag}(d_{11}, d_{22},\dots,d_{nn})
$$
where $d_{ii}=\text{number of edges arriving at vertex i}$.
![[Drawing 2024-10-31 14.16.40.excalidraw.svg]]
$$
\mathbf{D}=\mathrm{diag}(2,3,2,2,3)
$$
$$
\mathbf{A}= \begin{bmatrix}
0 & 1 & 0 & 1 & 0 \\
1 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 1 \\
0 & 1 & 1 & 1 & 0
\end{bmatrix}
$$

## Laplacian Matrix
$$
\mathbf{L}=\mathbf{D}-\mathbf{A}
$$
$$
\mathbf{L}=\begin{bmatrix}
2 & 0 & 0 & 0 & 0 \\
0 & 3 & 0 & 0 & 0 \\
0 & 0 & 2 & 0 & 0 \\
0 & 0 & 0 & 2 & 0 \\
0 & 0 & 0 & 0 & 3
\end{bmatrix} - \begin{bmatrix}
0 & 1 & 0 & 1 & 0 \\
1 & 0 & 1 & 0 & 1 \\
0 & 1 & 0 & 0 & 1 \\
1 & 0 & 0 & 0 & 1 \\
0 & 1 & 1 & 1 & 0
\end{bmatrix} = \begin{bmatrix}
2 & -1 & 0 & -1 & 0 \\
-1 & 3 & -1 & 0 & -1 \\
0 & -1 & 2 & 0 & -1 \\
-1 & 0 & 0 & 2 & -1 \\
0 & -1 & 0 & -1 & 3
\end{bmatrix}
$$
## Graph Partitioning - Problem
![[cut graph]]
How to make a minimal cut to sub-divide (partition) a graph into two simple & connected graphs of comparable size?

#### Fact (Fiedler's Method)
The first non-zero eigenvalue and corresponding eigenvector give a good graph partition as in Problem.

<u>Fact 1:</u> 0 is an eigenvalue of $\mathbf{L}$. The sum of of all the columns in $\mathbf{L}$ is 0. This tells you the eigenvector is $\begin{bmatrix}1\\1\\1\\ \vdots\\1\end{bmatrix}$.
<u>Fact 2:</u> eigenvalues of $\mathbf{L}$ are $\lambda_{1}=0<\lambda_{2}\leq\dots\leq \lambda_{n}$. ("$\mathbf{L}$ is a nonnegative matrix" = "the eigenvalues of $\mathbf{L}$ are all positive").

<u>Def.</u> $\bar{\mathbf{v}}$ is (the) eigenvector for $\lambda_{2}$. (Fiedler vector) (There can be more than one if multiplicity is higher/$\lambda_{2}=\lambda_{3}$ etc.)

E.g. for this graph ($L_{2}$):
$\lambda_{1}=0$, $\lambda_{1}=0.358$, $\lambda_{3}=2$...
$\bar{\mathbf{v}}=\begin{bmatrix}0.48\\-0.15\\0.31\\-0.35\\-0.35\\0.48\\-0.42\end{bmatrix}$

**Fiedler method:** partition $V=V_{+} U V_{-}$.
$$
V_{+}=\{i:\bar{v}_{i}>0\}=\{1,3,6\}
$$
$$
V_{-}=\{i:\bar{v}_{i}<0\}=\{2,4,5,7\}
$$
V+ corresponds to the left (Triangle), V- corresponds to the right (square)

Continued at [[11-14-2024 - Portfolio Optimization]]