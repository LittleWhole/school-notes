**Operational Semantics** - deriving meanings based on operations
**Target language** - language we're trying to describe
**Meta language** - language we use to describe the target

$$
E \to E+E|n,n \in \mathbb{Z}
$$
Then - definition of this language:
![[Drawing 2025-03-27 15.46.56.excalidraw.svg]]
Well defined - not underspecified

## Prove `1+2=3` in OCaml using this definition
![[Drawing 2025-03-27 15.50.37.excalidraw.svg]]

## Racket
$$
R\to(+ R R) | n, n \in \mathbb{Z}
$$
![[Drawing 2025-03-27 15.52.41.excalidraw.svg]]

# Lookup Table/Environment
![[Drawing 2025-03-27 16.12.58.excalidraw.svg]]