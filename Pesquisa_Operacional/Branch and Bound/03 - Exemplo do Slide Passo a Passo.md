---
tags: [pesquisa-operacional, PLI, branch-and-bound, exemplo]
---

# 03 — Exemplo do Slide Passo a Passo

← [[02 - O Método Branch and Bound Passo a Passo]] · Próximo: [[04 - Exercícios Resolvidos]]

## O problema

$$
\begin{aligned}
\max\ z &= 21x_1 + 11x_2 \\
\text{s.a. } & 7x_1 + 4x_2 \le 13 \\
& x_1, x_2 \ge 0 \text{ e inteiros}
\end{aligned}
$$

![[BB-s15-exemplo.png]]

> [!info] Para conferir no final
> Só existem **6 pontos inteiros viáveis**:
>
> | $(x_1; x_2)$ | (0;0) | (0;1) | (0;2) | (0;3) | (1;0) | (1;1) |
> |---|---|---|---|---|---|---|
> | $z$ | 0 | 11 | 22 | **33** | 21 | 32 |
>
> O ótimo é $z = 33$ em $(0;\,3)$. A graça é chegar nele **sem** listar tudo — em problemas reais isso seria impossível.

### Como resolver a relaxação de cada nó (truque para este exemplo)

Cada nó é um PL com 2 variáveis, então dá para resolver **graficamente**: listar os **vértices** da região viável, calcular $z$ em cada um e pegar o maior.

Um atalho útil aqui, já que só há uma restrição "de recurso" ($7x_1 + 4x_2 \le 13$): compare o **lucro por unidade de recurso** de cada variável:

$$
x_1: \frac{21}{7} = 3 \qquad\qquad x_2: \frac{11}{4} = 2{,}75
$$

$x_1$ rende mais por unidade de recurso, então a relaxação sempre tenta **encher $x_1$ primeiro** (até onde as restrições do nó deixarem) e usa o que sobra em $x_2$.

### Controle que vamos manter

- **Lista de nós abertos** $L$ (o slide explora na ordem de criação: R, A, B, C, D, …).
- **Incumbente** $z^*$: começa em $-\infty$ (ainda não temos nenhuma solução inteira).

---

## Nó R (raiz) — só as restrições originais

**Restrições:** $7x_1 + 4x_2 \le 13$, $x_1, x_2 \ge 0$.

**Resolvendo a relaxação** (vértices do triângulo):

| Vértice | Como sai | $z = 21x_1 + 11x_2$ |
|---|---|---|
| $(0;\,0)$ | origem | 0 |
| $(13/7;\,0) = (1{,}86;\,0)$ | $x_2 = 0 \Rightarrow 7x_1 = 13$ | **39** ← máximo |
| $(0;\,13/4) = (0;\,3{,}25)$ | $x_1 = 0 \Rightarrow 4x_2 = 13$ | 35,75 |

$\bar{x} = (1{,}86;\,0)$, $\bar{z} = 39$.

**Decisão:**
- Viável ✔ · $z^* = -\infty$, então não poda por (Q) ✔ · $x_1 = 1{,}86$ é **fracionário** ✘.
- → **Ramificar em $x_1$**: $\lfloor 1{,}86 \rfloor = 1$ e $\lceil 1{,}86 \rceil = 2$.
  - **A:** $x_1 \ge 2$
  - **B:** $x_1 \le 1$

> [!tip] O que já sabemos
> O ótimo inteiro é **no máximo 39**. Esse é o limitante superior global agora.

![[BB-s16-no-R.png]]

---

## Nó A — originais + $x_1 \ge 2$

Com $x_1 \ge 2$, o recurso gasto só por $x_1$ já é $7 \cdot 2 = 14 > 13$. Não existe nenhum ponto (nem fracionário) que satisfaça as duas restrições: a faixa $x_1 \ge 2$ não encosta no triângulo.

**Decisão:** relaxação **inviável** → **poda (I)**.

![[BB-s17-no-A.png]]

---

## Nó B — originais + $x_1 \le 1$

Agora $x_1$ só pode ir até 1. Pelo atalho: enche $x_1 = 1$ (gasta 7 de recurso), sobram $13 - 7 = 6$ para $x_2$ → $x_2 = 6/4 = 1{,}5$.

Conferindo pelos vértices:

| Vértice | $z$ |
|---|---|
| $(0;\,0)$ | 0 |
| $(1;\,0)$ | 21 |
| $(1;\,1{,}5)$ — encontro de $x_1 = 1$ com $7x_1 + 4x_2 = 13$ | **37,5** ← máximo |
| $(0;\,3{,}25)$ | 35,75 |

$\bar{x} = (1;\,1{,}5)$, $\bar{z} = 37{,}5$.

**Decisão:**
- Viável ✔ · $37{,}5 > z^* = -\infty$ ✔ · $x_2 = 1{,}5$ é **fracionário** ✘.
- → **Ramificar em $x_2$**: $\lfloor 1{,}5 \rfloor = 1$, $\lceil 1{,}5 \rceil = 2$.
  - **C:** $x_2 \le 1$
  - **D:** $x_2 \ge 2$

> [!note] Repare
> O limitante caiu de 39 para 37,5. Cortamos a parte $1 < x_1 < 1{,}86$ do triângulo, mas nenhum ponto inteiro foi perdido.

![[BB-s18-no-B.png]]

---

## Nó C — originais + $x_1 \le 1$ + $x_2 \le 1$

A região virou o quadrado $[0,1] \times [0,1]$ (a restrição original $7 + 4 = 11 \le 13$ nem chega a cortar).

| Vértice | $z$ |
|---|---|
| $(0;\,0)$ | 0 |
| $(1;\,0)$ | 21 |
| $(0;\,1)$ | 11 |
| $(1;\,1)$ | **32** ← máximo |

$\bar{x} = (1;\,1)$, $\bar{z} = 32$ — **inteira!**

**Decisão:**
- Viável ✔ · $32 > -\infty$ ✔ · solução **inteira** ✔.
- → **Poda (O)** e **primeira incumbente**: $z^* = 32$, $x^* = (1;\,1)$.

> [!success] Primeira solução inteira
> Agora temos um limitante **inferior**: o ótimo é **pelo menos 32**. Qualquer nó futuro com $\bar{z} \le 32$ pode ser podado por qualidade.

![[BB-s19-no-C.png]]

---

## Nó D — originais + $x_1 \le 1$ + $x_2 \ge 2$

Agora $x_2$ tem que ser pelo menos 2 (gasta $4 \cdot 2 = 8$ de recurso). Sobram $13 - 8 = 5$ para $x_1$ → $x_1 = 5/7 \approx 0{,}71$ (respeita $x_1 \le 1$). Como $x_1$ rende mais que $x_2$, não compensa aumentar $x_2$ além de 2.

Sobrou só o triângulo pequeno no alto:

| Vértice | $z$ |
|---|---|
| $(0;\,2)$ | 22 |
| $(5/7;\,2) \approx (0{,}71;\,2)$ | $21 \cdot \tfrac{5}{7} + 22 = 15 + 22 =$ **37** ← máximo |
| $(0;\,3{,}25)$ | 35,75 |

$\bar{x} = (0{,}71;\,2)$, $\bar{z} = 37$.

**Decisão:**
- Viável ✔ · $37 > z^* = 32$ → o ramo **ainda pode melhorar**, não poda por (Q) ✔ · $x_1 = 0{,}71$ **fracionário** ✘.
- → **Ramificar em $x_1$**: $\lfloor 0{,}71 \rfloor = 0$, $\lceil 0{,}71 \rceil = 1$.
  - **E:** $x_1 \le 0$ (ou seja, $x_1 = 0$)
  - **F:** $x_1 \ge 1$

![[BB-s20-no-D.png]]

---

## Nó E — originais + $x_1 \le 1$ + $x_2 \ge 2$ + $x_1 \le 0$

Com $x_1 = 0$, a restrição original vira $4x_2 \le 13 \Rightarrow x_2 \le 3{,}25$. Junto com $x_2 \ge 2$, a região é só o **segmento** $2 \le x_2 \le 3{,}25$ sobre o eixo $x_2$.

| Extremo | $z$ |
|---|---|
| $(0;\,2)$ | 22 |
| $(0;\,3{,}25)$ | **35,75** ← máximo |

$\bar{x} = (0;\,3{,}25)$, $\bar{z} = 35{,}75$.

**Decisão:**
- Viável ✔ · $35{,}75 > z^* = 32$ ✔ · $x_2 = 3{,}25$ **fracionário** ✘.
- → **Ramificar em $x_2$**: $\lfloor 3{,}25 \rfloor = 3$, $\lceil 3{,}25 \rceil = 4$.
  - **G:** $x_2 \le 3$
  - **H:** $x_2 \ge 4$

![[BB-s21-no-E.png]]

---

## Nó F — originais + $x_1 \le 1$ + $x_2 \ge 2$ + $x_1 \ge 1$

$x_1 \le 1$ e $x_1 \ge 1$ forçam $x_1 = 1$. Então:

$$
7(1) + 4x_2 \le 13 \;\Rightarrow\; x_2 \le 1{,}5
$$

o que **contradiz** $x_2 \ge 2$.

**Decisão:** **inviável** → **poda (I)**.

![[BB-s22-no-F.png]]

---

## Nó G — … + $x_1 \le 0$ + $x_2 \ge 2$ + $x_2 \le 3$

A região é o segmento $2 \le x_2 \le 3$ com $x_1 = 0$.

| Extremo | $z$ |
|---|---|
| $(0;\,2)$ | 22 |
| $(0;\,3)$ | **33** ← máximo |

$\bar{x} = (0;\,3)$, $\bar{z} = 33$ — **inteira!**

**Decisão:**
- Viável ✔ · $33 > z^* = 32$ ✔ · solução **inteira** ✔.
- → **Poda (O)** e **nova incumbente**: $z^* = 33$, $x^* = (0;\,3)$.

![[BB-s23-no-G.png]]

---

## Nó H — … + $x_1 \le 0$ + $x_2 \ge 2$ + $x_2 \ge 4$

Com $x_1 = 0$, a restrição original dá $x_2 \le 3{,}25$, incompatível com $x_2 \ge 4$.

**Decisão:** **inviável** → **poda (I)**.

**A lista de nós abertos ficou vazia** → o algoritmo termina. A incumbente é o ótimo:

> [!success] Resposta
> $$x^* = (0;\,3), \qquad z^* = 33$$
> Foram resolvidos **9 PLs** (R, A, B, C, D, E, F, G, H).

![[BB-s24-no-H.png]]

---

## Árvore completa

```mermaid
graph TD
    R["R<br>z̄ = 39<br>x̄ = (1,86; 0)"]
    A["A<br>inviável<br>(I)"]
    B["B<br>z̄ = 37,5<br>x̄ = (1; 1,5)"]
    C["C<br>z = 32, x = (1; 1)<br>(O) incumbente 32"]
    D["D<br>z̄ = 37<br>x̄ = (0,71; 2)"]
    E["E<br>z̄ = 35,75<br>x̄ = (0; 3,25)"]
    F["F<br>inviável<br>(I)"]
    G["G<br>z = 33, x = (0; 3)<br>(O) ÓTIMO"]
    H["H<br>inviável<br>(I)"]
    R -- "x1 ≥ 2" --> A
    R -- "x1 ≤ 1" --> B
    B -- "x2 ≤ 1" --> C
    B -- "x2 ≥ 2" --> D
    D -- "x1 ≤ 0" --> E
    D -- "x1 ≥ 1" --> F
    E -- "x2 ≤ 3" --> G
    E -- "x2 ≥ 4" --> H
    classDef inv fill:#f8d7e3,stroke:#c2185b,color:#000
    classDef int fill:#d4edda,stroke:#2e7d32,color:#000
    classDef frac fill:#e3ecf7,stroke:#1f4e8c,color:#000
    class A,F,H inv
    class C,G int
    class R,B,D,E frac
```

![[BB-s25-arvore.png]]

### Resumo nó a nó

| Ordem | Nó | Restrições extras | $\bar{x}$ | $\bar{z}$ | Decisão | $z^*$ depois |
|---|---|---|---|---|---|---|
| 1 | R | — | (1,86; 0) | 39 | ramifica $x_1$ | $-\infty$ |
| 2 | A | $x_1 \ge 2$ | — | — | poda (I) | $-\infty$ |
| 3 | B | $x_1 \le 1$ | (1; 1,5) | 37,5 | ramifica $x_2$ | $-\infty$ |
| 4 | C | $x_1 \le 1,\ x_2 \le 1$ | (1; 1) | 32 | poda (O) | **32** |
| 5 | D | $x_1 \le 1,\ x_2 \ge 2$ | (0,71; 2) | 37 | ramifica $x_1$ | 32 |
| 6 | E | … $x_1 \le 0$ | (0; 3,25) | 35,75 | ramifica $x_2$ | 32 |
| 7 | F | … $x_1 \ge 1$ | — | — | poda (I) | 32 |
| 8 | G | … $x_1 \le 0,\ x_2 \le 3$ | (0; 3) | 33 | poda (O) | **33** |
| 9 | H | … $x_1 \le 0,\ x_2 \ge 4$ | — | — | poda (I) | 33 |

---

## Evolução dos limitantes (e do gap)

O **limitante superior global** é o maior $\bar{z}$ entre os nós que ainda podem gerar algo (os "abertos", ainda não ramificados). A **incumbente** é o melhor inteiro até o momento.

| Após resolver | Nós abertos | Limitante sup. | Incumbente $z^*$ | Gap |
|---|---|---|---|---|
| R | R | 39 | — | — |
| A, B | B | 37,5 | — | — |
| C, D | D | 37 | 32 | $\frac{37 - 32}{37} = 13{,}5\%$ |
| E, F | E | 35,75 | 32 | $\frac{35{,}75 - 32}{35{,}75} = 10{,}5\%$ |
| G, H | — | 33 | 33 | **0%** → ótimo provado |

- O limitante superior **só desce** e a incumbente **só sobe**; quando se encontram, acabou.
- Se precisássemos parar depois de C e D, já saberíamos que a solução 32 está **no máximo 13,5%** abaixo do ótimo.

![[BB-s26-evolucao.png]]

---

## A ordem de exploração importa

Suponha que, depois de ramificar B, exploremos **primeiro o ramo D** (busca em profundidade):

1. D → E → G: acha a incumbente $z^* = 33$ logo;
2. F e H: inviáveis (I);
3. só então C: $\bar{z} = 32 \le 33$ → **poda por qualidade (Q)**.

Ou seja, C nem precisaria ter sua solução examinada como candidata. Neste exemplo pequeno a economia é pouca, mas em problemas grandes uma boa incumbente cedo permite podar **muitos** nós por (Q).

![[BB-s27-ordem.png]]

---

## Conferindo no GLPK

```text
exemplo-bb.lp
Maximize
    z: 21 x1 + 11 x2
Subject To
    c1: 7 x1 + 4 x2 <= 13
General
    x1
    x2
End
```

```bash
glpsol --lp exemplo-bb.lp -o sol.txt     # PLI → z = 33 em (0; 3)
glpsol --lp exemplo-bb.lp --nomip        # só a relaxação → z̄ = 39 em (1,86; 0)
```

Agora tente sozinho: [[04 - Exercícios Resolvidos]].
