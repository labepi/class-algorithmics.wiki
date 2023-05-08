# Introduction

A possibilidade de utilizar um conjunto de dados ordenado pode facilitar a resolução de vários problemas na computação.
Um deles é um problema de busca, que pode facilmente sair de ordem linear $\Theta(n)$ para $\Theta(\log_2 n)$ com o algoritmo de busca binária.
Por essa razão, existem diversos algoritmos de ordenação desenvolvidos por meio da utilização de diferentes técnicas.
Neste documento, serão apresentados alguns desses algoritmos e as técnicas utilizadas para criá-los.

## Bubble Sort

Ordenação `bubble-sort()`.

`  `$\text{algorithm bubble-sort}(v, n)$  
`1.`$\qquad \text{swapped} \leftarrow \text{true}$  
`2.`$\qquad \text{while swapped do}$  
`3.`$\qquad|\qquad \text{swapped} \leftarrow \text{false}$  
`4.`$\qquad|\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`5.`$\qquad|\qquad|\qquad \text{if } v[i] > v[i + 1] \text{ then}$  
`6.`$\qquad|\qquad|\qquad|\qquad \text{swap}(v[i], v[i + 1])$  
`7.`$\qquad|\qquad|\qquad|\qquad \text{swapped} \leftarrow \text{true}$  

>![Bubble](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-b.svg)  
> **Figura**: Tempo de execução do Bubble Sort: pior caso e tempo esperado $\Theta(n^2)$, melhor caso $\Theta(n)$.

## Selection Sort

Ordenação por seleção `selection-sort()`.

`  `$\text{algorithm s}\text{election-sort}(v, n)$  
`1.`$\qquad \text{for } i \text{ from } 1 \text{ to } (n - 1) \text{ do}$  
`2.`$\qquad|\qquad m \leftarrow i$  
`3.`$\qquad|\qquad \text{for } j \text{ from } (i + 1) \text{ to } n \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{if } v[m] > v[j] \text{ then}$  
`5.`$\qquad|\qquad|\qquad|\qquad m \leftarrow j$  
`6.`$\qquad|\qquad \text{swap}(v[m], v[i])$

>![Selection](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-s.svg)  
> **Figura**: Tempo de execução do Selection Sort: $\Theta(n^2)$.

>![Bubble vs Selection](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-bs.svg)  
> **Figura**: Comparação entre o Bubble Sort e o Selection Sort.

# Decrease to Conquer

## Insertion Sort

`  `$\text{algorithm insertion-sort}(v, n)$  
`1.`$\qquad \text{for } e \text{ from } 2 \text{ to } n \text{ do}$  
`2.`$\qquad|\qquad i \leftarrow e$  
`3.`$\qquad|\qquad \text{while } i \gt 1 \text{ and } v[i - 1] \gt v[i] \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{swap}(v[i - 1], v[i])$  
`5.`$\qquad|\qquad|\qquad i \leftarrow i - 1$  

>![Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-i.svg)  
> **Figura**: Tempo de execução do Insertion Sort: pior caso e tempo esperado $\Theta(n^2)$, melhor caso $\Theta(n)$.

>![Bubble vs Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-bi.svg)  
> **Figura**: Comparação entre o Bubble Sort e o Insertion Sort.

>![Bubble vs Selection vs Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot.svg)  
> **Figura**: Comparação entre o Bubble Sort, Selection Sort e Insertion Sort.

## Recursive Insertion Sort 

`  `$\text{algorithm insertion-sort}(v, n, e)$  
`1.`$\qquad \text{if } e \leq n \text{ then}$  
`2.`$\qquad|\qquad i \leftarrow e$  
`3.`$\qquad|\qquad \text{while } (i \gt 1) \text{ and } (v[i - 1] \gt v[i]) \text{ do}$  
`4.`$\qquad|\qquad|\qquad \text{swap}(v[i - 1], v[i])$  
`5.`$\qquad|\qquad|\qquad i \leftarrow i - 1$  
`6.`$\qquad|\qquad \text{insertion-sort}(v, n, e + 1)$  

>![Recursive Insertion](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-ri.svg)  
> **Figura**: Tempo de execução esperado do Insertion Sort recursivo: $\Theta(n^2)$.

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

> ![Merge](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-m.svg)  
> **Figura**: Tempo de execução do Merge Sort: $\Theta(n{\log_2 n})$.

>![Merge vs Selection](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-ms.svg)  
> **Figura**: Comparação entre o Merge Sort e o Selection Sort.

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
`11.`$\qquad|\qquad w[c[d]] \leftarrow v[i]$  
`12.`$\qquad|\qquad c[d] \leftarrow c[d] - 1$  
`13.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
`14.`$\qquad|\qquad v[i] \leftarrow w[i]$  

![Counting](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-c.svg)

![Counting vs Quick vs Merge](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-cqm.svg)

![Counting Memory](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/sorting/data/plot-cm.svg)