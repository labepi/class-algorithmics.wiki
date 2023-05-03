# Introduction

Ordenação `bubble-sort()`.

`  `$\text{algorithm bubble-sort}(v, n)$  
`1.`$\qquad \text{swapped} \leftarrow \text{true}$  
`2.`$\qquad \text{while swapped do}$  
`3.`$\qquad|\qquad \text{swapped} \leftarrow \text{false}$  
`4.`$\qquad|\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`5.`$\qquad|\qquad|\qquad \text{if } v[i] > v[i + 1] \text{ then}$  
`6.`$\qquad|\qquad|\qquad|\qquad \text{swap}(v[i], v[i + 1])$  
`7.`$\qquad|\qquad|\qquad|\qquad \text{swapped} \leftarrow \text{true}$  

Ordenação por seleção `selection-sort()`.

`  `$\text{algorithm s}\text{election-sort}(v, n)$  
`1.`$\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`2.`$\qquad|\qquad m \leftarrow i$  
`3.`$\qquad|\qquad \text{for } j \text{ from } (i + 1) \text{ to } n \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{if } v[m] > v[j] \text{ then}$  
`5.`$\qquad|\qquad|\qquad|\qquad m \leftarrow j$  
`6.`$\qquad|\qquad \text{swap}(v[m], v[i])$

# Decrease to Conquer

`  `$\text{algorithm inserction-sort}(v, n)$  
`1.`$\qquad \text{for } s \text{ from } 2 \text{ to } n \text{ do}$  
`2.`$\qquad|\qquad i \leftarrow s$  
`3.`$\qquad|\qquad \text{while } i \gt 1 \text{ and } v[i - 1] \gt v[i] \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{swap}(v[i - 1], v[i])$  
`5.`$\qquad|\qquad|\qquad i \leftarrow i - 1$  

`  `$\text{algorithm inserction-sort}(v, n, s:2)$  
`1.`$\qquad \text{if } s < n \text{ then}$  
`2.`$\qquad|\qquad i \leftarrow s$  
`3.`$\qquad|\qquad \text{while } i \gt 1 \text{ and } v[i - 1] \gt v[i] \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{swap}(v[i - 1], v[i])$  
`5.`$\qquad|\qquad|\qquad i \leftarrow i - 1$  
`6.`$\qquad|\qquad \text{inserction-sort}(v, n, s + 1)$  

# Divide to Conquer


`  `$\text{algorithm merge-sort}(v, s, e)$  
`1.`$\qquad \text{if } s < n \text{ then}$  
`2.`$\qquad|\qquad m \leftarrow \lfloor (s + e) / 2 \rfloor$  
`3.`$\qquad|\qquad \text{merge-sort}(v, s, m)$  
`4.`$\qquad|\qquad \text{merge-sort}(v, m + 1, e)$  
`5.`$\qquad|\qquad \text{merge}(v, s, m, e)$  


`  `$\text{algorithm merge}(v, s, m, e)$  
`2.`$\qquad p \leftarrow s$  
`2.`$\qquad q \leftarrow m + 1$  
`1.`$\qquad \text{for } i \text{ from } 1 \text{ to } (e - s + 1) \text{ then}$  
`2.`$\qquad|\qquad \text{if } v[p] < v[q] \text{ then}$  

# Space vs Time