# Introduction

[Donald Knuth](https://en.wikipedia.org/wiki/Donald_Knuth), em seu livro
[The Art of Computer Programming](https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming),
define como uma das propriedades básicas de algoritmos a finitude (*finiteness*).
Um algoritmo possui essa propriedade se as regras aplicadas por ele concluem em um período de tempo razoável.
Como quantificar o que é razoável ou não depende do problema o qual o algoritmo tenta resolver e do quão rápidos são os algoritmos já conhecidos que resolvem esse problema.

O desempenho de algoritmos quanto a finitude pode ser representado por equações que representam seu tempo de execução.
Por exemplo, dado o problema de busca por um elemento $k$ em um dado conjunto $V$, sabe-se que o algoritmo que tem como princípio comparar $k$ com todos os elementos de $V$ possui tempo de execução proporcional à $\|V\|$ (cardinalidade de $V$).
Considere o seguinte algoritmo.

`  `$\text{algorithm search}(V, k)$  
`1.`$\qquad n \leftarrow \|V\|$  
`2.`$\qquad \text{for } i \text{ from } 1 \text{ to } n \text{ do}$  
`3.`$\qquad|\qquad \text{if } V[i] = k \text{ then}$  
`4.`$\qquad|\qquad|\qquad \text{return } i$  
`5.`$\qquad \text{return } 0$

Caso o elemento $k$ não esteja no conjunto $V$, tem-se que o laço de repetição não irá terminar prematuramente com um retorno na linha 4.
Nesse cenário, denominado pior caso, o tempo de execução desse algoritmo depende apenas da quantidade de elementos em $V$, uma vez que o laço de repetição da linha 2 irá iterar sobre todos os elementos de $V$.
Considerando $n=\|V\|$ , e que o custo de execução em segundos da linha $i$ é dados por $c_i$, tem-se que o tempo de execução do algoritmo nesse caso pode ser representado pela equação
$$T_w(n)=c_1 + (n+1)c_2 + n c_3 + c_5\text{ ,}$$
onde o $w$ em $T_w(n)$ indica que o tempo é o de pior caso (do inglês, *worst*).

> **NOTA** - É um erro comum achar que a linha 2 executa apenas $n$ vezes. Como o laço de repetição precisa de uma condição de parada, o valor de $i$ chega até $\|V\| + 1$ e, nesse caso, o laço verifica que a condição de continuidade não é mais satisfeita e o algoritmo segue sua execução para a linha 5.

É possível reorganizar os termos da equação de forma a chegar na equação
$$T_w(n)=na+b \text{ ,}$$
onde a constante $a=c_2+c_3$ e a constante $b=c_1+c_2+c_5$.

# Implementation

Nessa seção, é descrito como é possível verificar o resultado analítico anterior a partir da implementação desse algoritmo em quatro em linguagens de programação distintas: C, Java, Python e Rust.

## C

Na linguagem C, uma das funções que podem ser utilizadas para estimar o tempo de execução de um trecho de código é a `clock_gettime()`.
Uma consulta ao manual da função (`man clock_gettime`) apresenta a seguinte descrição.

```c
SYNOPSIS
       #include <time.h>

       int clock_gettime(clockid_t clockid, struct timespec *tp);
```

A função `clock_gettime()` possui como descrição retornar o tempo do relógio especificado pelo primeiro parâmetro `clockid`.
Um dos possíveis relógios adequados para estimar o tempo de execução de uma função é aquele representado pela definição `CLOCK_MONOTONIC`.
O valor obtido é efeito colateral da função por meio da estrutura `struct timespec` passada como segundo parâmetro.
Considere abaixo a definição dessa estrutura.

```c
struct timespec {
    time_t   tv_sec;        /* seconds */
    long     tv_nsec;       /* nanoseconds */
};
```

Nessa estrutura são definidos dois campos: `time_t tv_sec` que armazena o tempo do relógio em segundos; e `long tv_nsec` que armazena a quantidade de nanossegundos passados desde o último segundo.
No código escrito em linguagem C abaixo é possível verificar a precisão do relógio utilizando-o para medir o tempo de execução da chamada `sleep(1)`.

```c
#include <stdio.h>
#include <time.h>
#include <unistd.h>

int main(int argc, char **argv)
{
    struct timespec a, b;
    unsigned int t;

    clock_gettime(CLOCK_MONOTONIC, &b);
    sleep(1);
    clock_gettime(CLOCK_MONOTONIC, &a);

    t = (a.tv_sec * 1e9 + a.tv_nsec) - (b.tv_sec * 1e9 + b.tv_nsec);

    printf("%u\n", t);

    return 0;
}
```
> **NOTA** - Estilo de codificação ou escrita em uma determinada linguagem é uma questão subjetiva, mas é interessante verificar o que os maiores grupos de desenvolvimento de *software* têm a oferecer sobre o assunto. Nesse sentido, destacam-se o [Linux Kernel Coding Style](https://www.kernel.org/doc/html/v4.10/process/coding-style.html) e o [GNU Coding Standards](https://www.gnu.org/prep/standards/standards.html).

Nesse código, a marcação do relógio é guardada logo antes e logo após a chamada da função `sleep(1)`.
Realizando os cálculos necessários para tornar compatível as operações entre as duas grandezas sendo utilizadas (um segundo é igual a $10^9$ nanossegundos), é possível estimar quanto tempo se passou entre as duas chamadas da função `clock_gettime()`.
Ao se compilar e executar o programa acima é possível verificar que a saída do programa apresenta o valor `1000145992`.

```console
term@alg$ gcc -Wall Measure.c -o Measure
term@alg$ ./Measure 
1000145992
```

Esse valor representa um pouco mais de um segundo, especificamente 1 segundo, 145 microssegundos e 992 nanossegundos.
É importante verificar que mesmo realizando a mesma chamada `sleep(1)`, esse tempo varia pois, durante a execução, o sistema operacional orquestra vários processos no compartilhamento dos recursos computacionais.
Por exemplo, considere o comando abaixo.

```console
term@alg$ for i in {1..5}; do ./Measure; done
1000136366
1000161522
1000144411
1000143473
1000094428
```

Nesse comando tem-se 5 (cinco) execuções sucessivas do programa compilado `Measure` e, em todas, o valor estimado de tempo de execução da chamada `sleep(1)` foi um pouco diferente.
Considerando agora o algoritmo de busca descrito no início do documento, tem-se a seguinte função.

```c
int search(int *v, unsigned int n, int k)
{
    while (n-- > 0)
    {
        if (v[n] == k)
            return n;
    }
    return -1;
}
```

Ao se criar um vetor de tamanho $n=10000$ e substituir a chamada de `sleep(1)` na função principal `main()` pela chamada `search(v, n, k)`, onde a variável `k` representa um valor que não está contido no vetor `v` de tamanho `n`, é possível verificar o seguinte gráfico.

![Busca em C.](https://github.com/jpzm/class-algorithmics/blob/main/performance/data/n-10000/plot-c.svg)

O gráfico acima foi gerado com o programa [Gnuplot](http://www.gnuplot.info/) utilizando como base 60 amostras de execução gerados por um programa compilado a partir do arquivo [`Measure.c`](https://github.com/jpzm/class-algorithmics/blob/main/performance/Measure.c).
O código da função `main()` é apresentado a seguir.

```c
int main(int argc, char **argv)
{
    struct timespec a, b;
    unsigned int t;
    
    unsigned int n = atoi(argv[1]);
    int i, *v;

    v = (int *) malloc(n * sizeof(int));

    for (i = 0; i < n; i++)
        v[i] = i;

    clock_gettime(CLOCK_MONOTONIC, &b);
    search(v, n, n);
    clock_gettime(CLOCK_MONOTONIC, &a);

    t = (a.tv_sec * 1e9 + a.tv_nsec) - (b.tv_sec * 1e9 + b.tv_nsec);

    printf("%u\n", t);

    free(v);

    return 0;
}
```

Nesse código é possível verificar que a variável `n` é definida com base no segundo argumento (`argv[1]`) passado pela linha de comando do *shell*.
Após converter o valor passado como uma cadeia de caracteres em inteiro por maio da função `atoi()`, é criado um bloco de memória capaz de guardar $n$ valores de tamanho `sizeof(int)`.
Esse bloco de memória tem seu endereço armazenado na posição de memória associada a variável `v`.
Em seguida, o vetor representado por `v` é preenchido com valores de $0$ até $(n-1)$.
Toda essa preparação é necessária para que o função de busca `search()` possa ser chamada de forma correta.
Ao inseri-la entre as duas chamadas de `clock_gettime()`, e passar como chave de busca o valor de $n$, pode-se estimar o tempo de execução de pior caso para o valor de $n$ passado como argumento.

> **NOTA** - É importante reforçar que antes do retorno da função principal `main()` a porção de memória alocada de forma dinâmica foi liberada com a função `free()`.

```console
term@alg$ gcc -Wall Measure.c -o Measure
term@alg$ ./Measure 10000
25383
```

É possível ainda repetir experimento acima uma quantidade definida de vezes.
Por exemplo, para 60 execuções com o valor de $n=10000$ pode-se utilizar o seguinte comando.

```console
term@alg$ for i in {1..60}; do echo $i `./Measure 10000`; done
1 22927
2 22948
3 22914
[...]
58 25536
59 25513
60 25536
```

Se esses dados forem salvos, por exemplo, em arquivo chamado `c.txt`, é possível gerar o gráfico mostrado acima com o seguinte comando.

```console
term@alg$ gnuplot
[...]
gnuplot> plot "c.txt" with linespoints
```

Dentro do *prompt* do Gnuplot, utiliza-se o comando `plot` para gerar um gráfico.
O primeiro parâmetro, `c.txt` no exemplo acima, é o arquivo que contêm os dados das coordenadas $x$ e $y$ de cada ponto separados por linha.
A opção `with` complementada com `linespoints` define que cada ponto $(x,y)$ terá uma marca e que eles serão interpolados com uma linha (segmento de reta).

## Java

Na linguagem Java, uma das funções que podem ser utilizadas para estimar o tempo de execução de um trecho de código é a [`java.lang.System.nanoTime()`](https://docs.oracle.com/javase/7/docs/api/java/lang/System.html#nanoTime()).
No código escrito em linguagem Java abaixo é possível verificar a precisão do relógio utilizando-o para medir o tempo de execução da chamada [`java.lang.Thread.sleep()`](https://docs.oracle.com/javase/7/docs/api/java/lang/Thread.html#sleep(long)) para $1000$ milissegundos.

```java
import java.lang.System;
import java.lang.Thread;

public class Measure
{
    public static void main(String[] args) throws InterruptedException 
    {
        long a, b, t;

        b = java.lang.System.nanoTime();
        java.lang.Thread.sleep(1000);
        a = java.lang.System.nanoTime();

        t = (a - b);

        java.lang.System.out.println(t);
    }
}
```

> **NOTA** - No caso da linguagem Java, duas possíveis referências para padrão de escrita de código em Java são a [Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html) da Oracle; ou a [Java Style Guide](https://google.github.io/styleguide/javaguide.html) da Google.

De forma similar ao que foi apresentado para a linguagem C, nesse código, a marcação do relógio é guardada logo antes e logo após a chamada da função `java.lang.Thread.sleep(1000)`.
Ao se compilar e executar o programa acima é possível verificar que a saída do programa apresenta o valor `1000145992`.

```console
term@alg$ javac Measure.java 
term@alg$ java Measure 
1000237997
```

Esse valor representa um pouco mais de um segundo, especificamente 1 segundo, 237 microssegundos e 997 nanossegundos.
Ele é um pouco maior daquele apresentado pela medida obtida pelo código escrito em C.
Assim como acontece com o programa escrito em C, esse tempo varia pois, durante a execução, o sistema operacional orquestra vários processos no compartilhamento dos recursos computacionais.
Por exemplo, considere o comando abaixo.

```console
term@alg$ for i in {1..5}; do java Measure; done
1000274052
1000489930
1000244924
1000245987
1000244692
```

Considerando agora o algoritmo de busca descrito no início do documento, tem-se a seguinte classe `Measure` com o método `Measure.search()` em Java.

```java
public class Measure
{
    public static int search(ArrayList<Integer> v, int k)
    {
        int n = v.size();

        while (n-- > 0)
        {
            if (v.get(n) == k)
                return n;
        }

        return -1;
    }
}
```

Ao se criar um vetor de tamanho $n=10000$ e substituir a chamada de `java.lang.Thread.sleep(1000)` no método `Measure.main()` pela chamada `search(v, k)`, onde a variável `k` representa um valor que não está contido no vetor `v` de tamanho `n`, é possível verificar o seguinte gráfico.

![Busca em Java.](https://github.com/jpzm/class-algorithmics/blob/main/performance/data/n-10000/plot-j.svg)

O gráfico acima também foi gerado com o programa [Gnuplot](http://www.gnuplot.info/) utilizando como base 60 amostras de execução gerados por um programa compilado a partir do arquivo [`Measure.java`](https://github.com/jpzm/class-algorithmics/blob/main/performance/Measure.java).
O código do método `Measure.main()` é apresentado a seguir.

```java
    public static void main(String[] args) throws InterruptedException 
    {
        long a, b, t;
        int i;
        int n = java.lang.Integer.parseInt(args[0]);
        ArrayList<Integer> v = new ArrayList<Integer>();

        for (i = 0; i < n; i++)
            v.add(i);

        b = java.lang.System.nanoTime();
        search(v, n);
        a = java.lang.System.nanoTime();

        t = (a - b);

        java.lang.System.out.println(t);
    }
```

> **NOTA** - É recomendável o uso do método [`indexOf()`](https://docs.oracle.com/javase/7/docs/api/java/util/ArrayList.html#indexOf(java.lang.Object)) para busca quando se usa [`java.util.ArrayList`](https://docs.oracle.com/javase/8/docs/api/java/util/ArrayList.html). Porém, para fins didáticos, é utilizado nesse exemplo o mesmo procedimento para todas a linguagens.

Nesse código é possível verificar que a variável `n` é definida com base no primeiro argumento (`args[0]`) passado pela linha de comando do *shell*.
Após converter o valor passado como uma `String` em inteiro por meio da função `java.lang.Integer.parseInt()`, é associado a variável `v` um novo `ArrayList<Integer>` que logo em seguida é preenchido com valores de $0$ até $(n-1)$.
Toda essa preparação é necessária para que o função de busca `search()` possa ser chamada de forma correta.
Ao inseri-la entre as duas chamadas de `java.lang.System.nanoTime()`, e passar como chave de busca o valor de $n$, pode-se estimar o tempo de execução de pior caso para o valor de $n$ passado como argumento.

```console
term@alg$ javac Measure.java 
term@alg$ java Measure 10000
936498
```

Para gerar o gráfico apresentado, basta reproduzir os passos no final da Seção [C](#c).

## Python

Na linguagem Python, uma das funções que podem ser utilizadas para estimar o tempo de execução de um trecho de código é a [`time.time_ns()`](https://docs.python.org/3/library/time.html#time.time_ns). No código escrito em linguagem Python abaixo é possível verificar a precisão do relógio utilizando-o para medir o tempo de execução da chamada [`time.sleep()`](https://docs.python.org/3/library/time.html#time.sleep) para $1$ segundo.

```python
import time

if __name__ == "__main__":
    b = time.time_ns()
    time.sleep(1)
    a = time.time_ns()
    t = a - b
    print(t)
```

> **NOTA** - No caso da linguagem Python, duas possíveis referências para padrão de escrita de código são a [Style Guide for Python Code](https://peps.python.org/pep-0008/) (PEP 8); ou a [Python Style Guide](https://google.github.io/styleguide/pyguide.html) da Google.

De forma similar ao que foi apresentado para a linguagem C, nesse código, a marcação do relógio é guardada logo antes e logo após a chamada da função `time.sleep(1)`.
Ao se executar o programa acima é possível verificar que a saída do programa apresenta o valor `1001188089`.

```console
term@alg$ python Measure.py
1001188089
```

Esse valor representa um pouco mais de um segundo, especificamente 1 segundo, 1 milissegundo, 188 microssegundos e 89 nanossegundos.
Ele é um pouco maior daquele apresentado pela medida obtida pelo código escrito em C.
Assim como acontece com o programa escrito em C, esse tempo varia pois, durante a execução, o sistema operacional orquestra vários processos no compartilhamento dos recursos computacionais.
Por exemplo, considere o comando abaixo.

```console
term@alg$ for i in {1..5}; do python Measure.py; done
1001247334
1001270126
1000770182
1001182344
1001363186
```

Considerando agora o algoritmo de busca descrito no início do documento, tem-se a seguinte definição de função `search()` em Python.

```python
def search(v, k):
    n = len(v)
    while (n > 0):
        n = n - 1
        if v[n] == k:
            return n
    return -1
```

Ao se criar um vetor de tamanho $n=10000$ e substituir a chamada de `time.sleep(1)` no código principal pela chamada `search(v, k)`, onde a variável `k` representa um valor que não está contido no vetor `v` de tamanho `n`, é possível verificar o seguinte gráfico.

![Busca em Python.](https://github.com/jpzm/class-algorithmics/blob/main/performance/data/n-10000/plot-p.svg)

O gráfico acima também foi gerado com o programa [Gnuplot](http://www.gnuplot.info/) utilizando como base 60 amostras de execução gerados por um programa compilado a partir do arquivo [`Measure.py`](https://github.com/jpzm/class-algorithmics/blob/main/performance/Measure.py).
O código da seção principal é apresentado a seguir.

```python
if __name__ == "__main__":
    n = int(sys.argv[1])
    v = list(range(n))
    b = time.time_ns()
    search(v, n)
    a = time.time_ns()
    t = a - b
    print(t)
```

> **NOTA** - É recomendável o uso do método [`index()`](https://docs.python.org/3/tutorial/datastructures.html) para busca quando se usa listas. Porém, para fins didáticos, é utilizado nesse exemplo o mesmo procedimento para todas a linguagens.

Nesse código é possível verificar que a variável `n` é definida com base no primeiro argumento (`sys.argv[1]`) passado pela linha de comando do shell.
Após converter o valor passado como uma String em inteiro por meio da função `int()`, é associado a variável `v` uma nova lista preenchida com valores de $0$ até $(n-1)$ com a ajuda da função `range()`.
Toda essa preparação é necessária para que o função de busca `search()` possa ser chamada de forma correta.
Ao inseri-la entre as duas chamadas de `time.time_ns()`, e passar como chave de busca o valor de $n$, pode-se estimar o tempo de execução de pior caso para o valor de passado como argumento.

```console
term@alg$ python Measure.py 10000
603745
```

Para gerar o gráfico apresentado, basta reproduzir os passos no final da Seção [C](#c).

## Rust

Na linguagem Rust, uma das funções que podem ser utilizadas para estimar o tempo de execução de um trecho de código é a [`time::Instant::now()`](https://doc.rust-lang.org/std/time/struct.Instant.html#method.now).
No código escrito em linguagem Rust abaixo é possível verificar a precisão do relógio utilizando-o para medir o tempo de execução da chamada [`thread::sleep()`](https://doc.rust-lang.org/stable/std/thread/fn.sleep.html) para $1$ segundo (`time::Duration::from_secs(1)`).

```rust
use std::{thread, time};

fn main()
{
    let duration = time::Duration::from_secs(1);

    let now = time::Instant::now();
    thread::sleep(duration);
    let measure = now.elapsed();

    println!("{}", measure.as_nanos());
}
```

> **NOTA** - No caso da linguagem Rust, a referência para padrão de escrita de código é a [Style Guidelines](https://doc.rust-lang.org/1.0.0/style/README.html).

De forma similar, mas um pouco mais elegante que nas demais linguagens, nesse código, a marcação do relógio é guardada logo antes pela chamada `thread::sleep(duration)` e a diferença já é computada logo após a chamada do método `thread::sleep(duration)` pelo método `now.elapsed()`.
Ao se compilar e executar o programa acima é possível verificar que a saída do programa apresenta o valor `1000236476`.

```console
term@alg$ rustc Measure.rs 
term@alg$ ./Measure 
1000236476
```

Esse valor representa um pouco mais de um segundo, especificamente 1 segundo, 236 microssegundos e 476 nanossegundos.
Ele é um pouco maior daquele apresentado pela medida obtida pelo código escrito em C.
Assim como acontece com o programa escrito em C, esse tempo varia pois, durante a execução, o sistema operacional orquestra vários processos no compartilhamento dos recursos computacionais.
Por exemplo, considere o comando abaixo.

```console
term@alg$ for i in {1..5}; do ./Measure; done
1000231835
1000248241
1000219463
1000156072
1000099578
```

Considerando agora o algoritmo de busca descrito no início do documento, tem-se a seguinte definição de função `search()` em Rust.

```rust
fn search(v: &mut Vec<i32>, k: i32) -> i32
{
    let mut n = v.len();

    while n > 0
    {
        n = n - 1;

        if v[n] == k
        {
            return n as i32;
        }
    }

    return -1;
}
```

Ao se criar um vetor de tamanho $n=10000$ e substituir a chamada de `thread::sleep(duration)` no código principal pela chamada `search(v, k)`, onde a variável `k` representa um valor que não está contido no vetor `v` de tamanho `n`, é possível verificar o seguinte gráfico.

![Busca em Rust.](https://github.com/jpzm/class-algorithmics/blob/main/performance/data/n-10000/plot-r.svg)

O gráfico acima também foi gerado com o programa [Gnuplot](http://www.gnuplot.info/) utilizando como base 60 amostras de execução gerados por um programa compilado a partir do arquivo [`Measure.rs`](https://github.com/jpzm/class-algorithmics/blob/main/performance/Measure.rs).
O código da função principal `main()` é apresentado a seguir.

```rust
fn main()
{
    let mut args: std::env::Args = env::args();
    let n: usize = args.nth(1).unwrap().parse().unwrap();
    let mut v: Vec<i32> = Vec::with_capacity(n);

    for i in 0..(n - 1)
    {
        v.push(i as i32);
    }

    let now = time::Instant::now();
    search(&mut v, n as i32);
    let measure = now.elapsed();

    println!("{}", measure.as_nanos());
}
```

> **NOTA** - É recomendável o uso do método [`position()`](https://doc.rust-lang.org/std/iter/trait.Iterator.html#method.position) para busca quando se usa listas. Porém, para fins didáticos, é utilizado nesse exemplo o mesmo procedimento para todas a linguagens.

Nesse código é possível verificar que a variável `n` é definida com base no primeiro argumento (`args.nth(1)`) passado pela linha de comando do shell.
Após converter o valor passado como uma String em inteiro por meio da função `parse()`, é associado a variável `v` uma estrutura do tipo [`Vec<i32>`](https://doc.rust-lang.org/std/vec/struct.Vec.html) preenchida com valores de $0$ até $(n-1)$.
Toda essa preparação é necessária para que o função de busca `search()` possa ser chamada de forma correta.
Ao inseri-la entre as chamadas ao relógio, e passar como chave de busca o valor de $n$, pode-se estimar o tempo de execução de pior caso para o valor de passado como argumento.

```console
term@alg$ ./Measure 10000
252003
```

Para gerar o gráfico apresentado, basta reproduzir os passos no final da Seção [C](https://github.com/jpzm/class-algorithmics/wiki#c).

# Comparison

No gráfico abaixo é possível comparar o comportamento das medidas de tempo de execução de cada uma das implementações do algoritmo de busca para o pior caso e com tamanho $n=10000$.

![Comparativo.](https://github.com/jpzm/class-algorithmics/blob/main/performance/data/n-10000/plot.svg)

É possível verificar que, dentre as linguagens testadas e utilizando-se dos códigos descritos na seção anterior, as implementações podem ser ordenadas pela performance da seguinte forma: C, Rust, Python e Java.
Ao se considerar a média das medidas de tempo de execução para a linguagem C ($\approx 25299\text{ ns}$) e para a linguagem Java ($\approx 924926\text{ ns}$), tem-se que o código em C executa, aproximadamente 36 vezes mais rápido que o equivalente em Java.

> **NOTA** - Apenas o tempo de execução não é parâmetro suficiente para escolha de uma determinada linguagem. Porém ele serve como base para o seguinte questionamento: a queda de performance de uma linguagem é significativa o suficiente para descartá-la mesmo considerando os demais requisitos para os quais ele é vantajosa?

Para um valor fixo de $n$ não é prudente generalizar o comportamento do tempo de execução de um programa.
Para isso, é razoável verificar como o tempo de execução se comporta quando o valor de $n$ varia.

```console
term@alg$ ./iterate.sh 

SYNTAX:
./iterate.sh <executions> <size-start> <size-pass> <size-end> <program> <name>

  <executions> - number of program execution iterations
  <size-start> - initial value of 'n' (size of the problem instance)
  <size-pass>  - increment value of 'n' (size of the problem instance)
  <size-end>   - final value of 'n' (size of the problem instance)
  <program>    - program string (name plus additional arguments)
  <name>       - base string used to create filenames
```

```console
term@alg$ ./iterate.sh 50 1000 100 1500 ./Measure c
term@alg$ ls *.txt
c-50-1000.txt  c-50-1200.txt  c-50-1400.txt  c.txt
c-50-1100.txt  c-50-1300.txt  c-50-1500.txt
```

```console
term@alg$ cat c.txt 
1000 1981.9 39.638 2238 1871 50 c-50-1000.txt
1100 1990.56 39.8112 2117 1885 50 c-50-1100.txt
1200 2094.18 41.8836 2155 2055 50 c-50-1200.txt
1300 3579.1 71.582 68727 2215 50 c-50-1300.txt
1400 2419.5 48.39 2508 2357 50 c-50-1400.txt
1500 2583.44 51.6688 2631 2516 50 c-50-1500.txt
```

![Comparativo C, Java, Python e Rust.](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/performance/data/n-100-100-900/plot.svg)

![Comparativo C e Rust.](https://raw.githubusercontent.com/jpzm/class-algorithmics/main/performance/data/n-100-100-900/plot-cr.svg)

# References

[1] Donald Knuth. [The Art of Computer Programming](https://en.wikipedia.org/wiki/The_Art_of_Computer_Programming).