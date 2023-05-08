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

![Bubble](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-b.svg)

Ordenação por seleção `selection-sort()`.

`  `$\text{algorithm s}\text{election-sort}(v, n)$  
`1.`$\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`2.`$\qquad|\qquad m \leftarrow i$  
`3.`$\qquad|\qquad \text{for } j \text{ from } (i + 1) \text{ to } n \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{if } v[m] > v[j] \text{ then}$  
`5.`$\qquad|\qquad|\qquad|\qquad m \leftarrow j$  
`6.`$\qquad|\qquad \text{swap}(v[m], v[i])$

![Selection](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-s.svg)

![Bubble vs Selection](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-bs.svg)

# Decrease to Conquer

## Insertion Sort

`  `$\text{algorithm insertion-sort}(v, n)$  
`1.`$\qquad \text{for } e \text{ from } 2 \text{ to } n \text{ do}$  
`2.`$\qquad|\qquad i \leftarrow e$  
`3.`$\qquad|\qquad \text{while } i \gt 1 \text{ and } v[i - 1] \gt v[i] \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{swap}(v[i - 1], v[i])$  
`5.`$\qquad|\qquad|\qquad i \leftarrow i - 1$  

![Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-i.svg)

![Bubble vs Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-bi.svg)

![Bubble vs Selection vs Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot.svg)

## Recursive Insertion Sort 

`  `$\text{algorithm insertion-sort}(v, n, e)$  
`1.`$\qquad \text{if } e \leq n \text{ then}$  
`2.`$\qquad|\qquad i \leftarrow e$  
`3.`$\qquad|\qquad \text{while } (i \gt 1) \text{ and } (v[i - 1] \gt v[i]) \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{swap}(v[i - 1], v[i])$  
`5.`$\qquad|\qquad|\qquad i \leftarrow i - 1$  
`6.`$\qquad|\qquad \text{insertion-sort}(v, n, e + 1)$  

![Recursive Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-ri.svg)

# Divide to Conquer

## Merge Sort

`  `$\text{algorithm merge-sort}(v, s, e)$  
`1.`$\qquad \text{if } s < e \text{ then}$  
`2.`$\qquad|\qquad m \leftarrow \lfloor (s + e) / 2 \rfloor$  
`3.`$\qquad|\qquad \text{merge-sort}(v, s, m)$  
`4.`$\qquad|\qquad \text{merge-sort}(v, m + 1, e)$  
`5.`$\qquad|\qquad \text{merge}(v, s, m, e)$  


`   `$\text{algorithm merge}(v, s, m, e)$  
` 1.`$\qquad p \leftarrow s$  
` 2.`$\qquad q \leftarrow m + 1$  
` 3.`$\qquad \text{for } i \text{ from } 1 \text{ to } (e - s + 1) \text{ do}$  
` 4.`$\qquad|\qquad \text{if } (q \gt e) \text{ or } ((p \leq m) \text{ and } (v[p] < v[q])) \text{ then}$  
` 5.`$\qquad|\qquad|\qquad w[i] \leftarrow v[p]$  
` 6.`$\qquad|\qquad|\qquad p \leftarrow p + 1$  
` 7.`$\qquad|\qquad \text{else}$  
` 8.`$\qquad|\qquad|\qquad w[i] \leftarrow v[q]$  
` 9.`$\qquad|\qquad|\qquad q \leftarrow q + 1$  
`10.`$\qquad \text{for } i \text{ from } 1 \text{ to } (e - s + 1) \text{ do}$  
`11.`$\qquad|\qquad v[s + i - 1] \leftarrow w[i]$  

![Merge](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-m.svg)

![Merge vs Selection](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-ms.svg)

## Quick Sort

`  `$\text{algorithm quick-sort}(v, s, e)$  
`1.`$\qquad \text{if } s < e \text{ then}$  
`2.`$\qquad|\qquad p \leftarrow \text{partition}(v, s, e)$  
`3.`$\qquad|\qquad \text{quick-sort}(v, s, p - 1)$  
`4.`$\qquad|\qquad \text{quick-sort}(v, p + 1, e)$  

`  `$\text{algorithm partition}(v, s, e)$  
`1.`$\qquad d \leftarrow s - 1$  
`2.`$\qquad \text{for } i \text{ from } s \text{ to } (e - 1) \text{ do}$  
`3.`$\qquad|\qquad \text{if } v[i] \leq v[e] \text{ then}$  
`4.`$\qquad|\qquad|\qquad d \leftarrow d + 1$  
`5.`$\qquad|\qquad|\qquad \text{swap}(v[d], v[i])$  
`6.`$\qquad \text{swap}(v[d + 1], v[e])$  
`7.`$\qquad \text{return }(d + 1)$  

![Quick](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-q.svg)

![Quick vs Merge](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-qm.svg)

# Space vs Time

## Comparison Counting

`   `$\text{algorithm counting-sort}(v, n)$  
` 1.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
` 2.`$\qquad|\qquad c[i] \leftarrow 0$  
` 3.`$\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
` 4.`$\qquad|\qquad \text{for } j \text{ from } (i + 1) \text{ to } n \text{ do}$  
` 5.`$\qquad|\qquad|\qquad \text{if } v[i] \lt v[j] \text{ then}$  
` 6.`$\qquad|\qquad|\qquad|\qquad c[j] \leftarrow c[j] + 1$  
` 7.`$\qquad|\qquad|\qquad \text{else}$  
` 8.`$\qquad|\qquad|\qquad|\qquad c[i] \leftarrow c[i] + 1$  
` 9.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
`10.`$\qquad|\qquad s[c[i] + 1] \leftarrow v[i]$  
`11.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
`12.`$\qquad|\qquad v[i] \leftarrow s[i]$  

## Distribution Counting

`   `$\text{algorithm distribution-sort}(v, n)$  
` 1.`$\qquad s \leftarrow \text{min}(v,n)$  
` 2.`$\qquad b \leftarrow \text{max}(v,n)$  
` 3.`$\qquad \text{for } i \text{ from } 1 \text{ to } (b - s + 1) \text{ do}$  
` 4.`$\qquad|\qquad c[i] \leftarrow 0$  
` 5.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
` 6.`$\qquad|\qquad c[v[i] - s + 1] \leftarrow c[v[i] - s + 1] + 1$  
` 7.`$\qquad \text{for } i \text{ from } 2 \text{ to } (b - s + 1) \text{ do}$  
` 8.`$\qquad|\qquad c[i] \leftarrow c[i] + c[i - 1]$  
` 9.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
`10.`$\qquad|\qquad d \leftarrow v[i] - s + 1$  
`11.`$\qquad|\qquad s[c[d]] \leftarrow v[i]$  
`12.`$\qquad|\qquad c[d] \leftarrow c[d] - 1$  
`13.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
`14.`$\qquad|\qquad v[i] \leftarrow s[i]$  