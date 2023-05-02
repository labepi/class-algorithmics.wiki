# Introduction

Ordenação por seleção.

`  `$\text{algorithm selection}(V, n)$  
`1.`$\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`2.`$\qquad|\qquad m \leftarrow i$  
`2.`$\qquad|\qquad \text{for } j \text{ from } (i + 1) \text{ to } n \text{ do}$  
`3.`$\qquad|\qquad|\qquad \text{if } V[m] > V[j] \text{ then}$  
`4.`$\qquad|\qquad|\qquad|\qquad m \leftarrow j$  
`5.`$\qquad \text{swap}(V[m], V[i])$

`  `$\text{algorithm bubble}(V, n)$  
`1.`$\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`2.`$\qquad|\qquad m \leftarrow i$  
`2.`$\qquad|\qquad \text{for } j \text{ from } (i + 1) \text{ to } n \text{ do}$  
`3.`$\qquad|\qquad|\qquad \text{if } V[m] > V[j] \text{ then}$  
`4.`$\qquad|\qquad|\qquad|\qquad m \leftarrow j$  
`5.`$\qquad \text{swap}(V[m], V[i])$

# Decrease to Conquer

# Divide to Conquer

# Space vs Time