---
tags: [pesquisa-operacional, PLI, branch-and-bound, exercicios]
---

# 04 — Exercícios Resolvidos

← [[03 - Exemplo do Slide Passo a Passo]] · [[00 - Índice Branch and Bound|Índice]]

> [!tip] Como usar
> Tente resolver cada exercício no papel (desenhe a árvore e escreva o motivo de cada poda) **antes** de abrir a resolução. As resoluções estão em blocos recolhidos — clique para expandir.
>
> Convenção usada: ramifica na **primeira** variável fracionária; explora os nós **na ordem em que foram criados** (igual ao exemplo do slide); filho "$\le$" criado antes do "$\ge$".

---

## Exercício 1 — Branch and Bound

$$
\begin{aligned}
\max\ z &= 2400x_1 + 1500x_2 \\
\text{s.a. } & x_1 + x_2 \le 6 \\
& 9x_1 + 5x_2 \le 45 \\
& x_1, x_2 \in \mathbb{Z}_+
\end{aligned}
$$

> [!example]- Resolução
> **Nó R (raiz).** Vértices da relaxação:
>
> | Vértice | $z$ |
> |---|---|
> | (0; 0) | 0 |
> | (5; 0) | 12 000 |
> | (3,75; 2,25) — encontro de $x_1 + x_2 = 6$ com $9x_1 + 5x_2 = 45$ | **12 375** |
> | (0; 6) | 9 000 |
>
> Encontro das retas: $x_2 = 6 - x_1 \Rightarrow 9x_1 + 30 - 5x_1 = 45 \Rightarrow x_1 = 3{,}75,\ x_2 = 2{,}25$.
> $\bar{z} = 12\,375$, $x_1$ fracionário → ramifica em $x_1$: **A:** $x_1 \le 3$, **B:** $x_1 \ge 4$.
>
> **Nó A** ($x_1 \le 3$). Vértices: (3; 0) → 7 200, (3; 3) → **11 700**, (0; 6) → 9 000. Em (3; 3): $9\cdot3 + 5\cdot3 = 42 \le 45$ ✔.
> $\bar{x} = (3;\,3)$ **inteira** → **poda (O)**, incumbente $z^* = 11\,700$.
>
> **Nó B** ($x_1 \ge 4$). Da 2ª restrição: $5x_2 \le 45 - 36 \Rightarrow x_2 \le 1{,}8$. Vértices: (4; 0) → 9 600, (5; 0) → 12 000, (4; 1,8) → **12 300**.
> $12\,300 > 11\,700$, $x_2 = 1{,}8$ fracionário → ramifica em $x_2$: **C:** $x_2 \le 1$, **D:** $x_2 \ge 2$.
>
> **Nó C** ($x_1 \ge 4,\ x_2 \le 1$). Com $x_2 = 1$: $9x_1 \le 40 \Rightarrow x_1 \le 4{,}44$. Vértices: (4; 1) → 11 100, (4,44; 1) → **12 166,67**, (5; 0) → 12 000, (4; 0) → 9 600.
> $12\,166{,}67 > 11\,700$, $x_1$ fracionário → ramifica em $x_1$: **E:** $x_1 \le 4$, **F:** $x_1 \ge 5$.
>
> **Nó D** ($x_1 \ge 4,\ x_2 \ge 2$). $9\cdot4 + 5\cdot2 = 46 > 45$ → **inviável, poda (I)**.
>
> **Nó E** ($x_1 = 4,\ x_2 \le 1$). $\bar{x} = (4;\,1)$, $\bar{z} = 11\,100 \le z^* = 11\,700$ → **poda (Q)** (é inteira, mas é pior que a incumbente).
>
> **Nó F** ($x_1 \ge 5,\ x_2 \le 1$). $9x_1 \le 45 \Rightarrow x_1 = 5,\ x_2 = 0$. $\bar{z} = 12\,000 > 11\,700$, inteira → **poda (O)**, **nova incumbente $z^* = 12\,000$**.
>
> Lista vazia → **ótimo $x^* = (5;\,0)$, $z^* = 12\,000$** (7 PLs resolvidos).
>
> ```mermaid
> graph TD
>     R["R<br>z̄ = 12375<br>(3,75; 2,25)"]
>     A["A<br>z = 11700, (3; 3)<br>(O) incumbente"]
>     B["B<br>z̄ = 12300<br>(4; 1,8)"]
>     C["C<br>z̄ = 12166,67<br>(4,44; 1)"]
>     D["D<br>inviável (I)"]
>     E["E<br>z̄ = 11100 ≤ 11700<br>(Q)"]
>     F["F<br>z = 12000, (5; 0)<br>(O) ÓTIMO"]
>     R -- "x1 ≤ 3" --> A
>     R -- "x1 ≥ 4" --> B
>     B -- "x2 ≤ 1" --> C
>     B -- "x2 ≥ 2" --> D
>     C -- "x1 ≤ 4" --> E
>     C -- "x1 ≥ 5" --> F
> ```
>
> | Após resolver | Limitante sup. | $z^*$ | Gap |
> |---|---|---|---|
> | R | 12 375 | — | — |
> | A, B | 12 300 | 11 700 | 4,9% |
> | C, D | 12 166,67 | 11 700 | 3,8% |
> | E, F | 12 000 | 12 000 | 0% |
>
> **Lição:** o arredondamento da raiz, (4; 2), é inviável ($9\cdot4 + 5\cdot2 = 46$), e o ótimo (5; 0) nem é "vizinho" de (3,75; 2,25).

---

## Exercício 2 — Relaxação

Resolva por Branch and Bound o exemplo da [[01 - Fundamentos (PLI e Relaxação Linear)#3. Arredondar não basta|relaxação]] e confirme que o ótimo é $z = 175$. Quantos nós foram necessários?

$$
\max\ z = 35x_1 + 70x_2 \quad \text{s.a. } 3x_1 + 7x_2 \le 17,\ \ 14x_1 - 11x_2 \le 18{,}2,\ \ x_1, x_2 \in \mathbb{Z}_+
$$

> [!example]- Resolução
> **Nó R.** Encontro das duas restrições: $\bar{x} = (2{,}4;\,1{,}4)$, $\bar{z} = 84 + 98 = 182$.
> (Confere: $3\cdot2{,}4 + 7\cdot1{,}4 = 17$ e $14\cdot2{,}4 - 11\cdot1{,}4 = 18{,}2$.)
> Ramifica em $x_1$: **A:** $x_1 \le 2$, **B:** $x_1 \ge 3$.
>
> **Nó A** ($x_1 \le 2$). Com $x_1 = 2$: $7x_2 \le 11 \Rightarrow x_2 \le 1{,}571$. $\bar{x} = (2;\,1{,}571)$, $\bar{z} = 70 + 110 = 180$.
> Ramifica em $x_2$: **C:** $x_2 \le 1$, **D:** $x_2 \ge 2$.
>
> **Nó B** ($x_1 \ge 3$). A 1ª restrição exige $x_2 \le (17 - 9)/7 = 1{,}14$; a 2ª exige $x_2 \ge (42 - 18{,}2)/11 = 2{,}16$. Contradição → **poda (I)**.
>
> **Nó C** ($x_1 \le 2,\ x_2 \le 1$). $\bar{x} = (2;\,1)$, $\bar{z} = 140$, inteira → **poda (O)**, $z^* = 140$.
>
> **Nó D** ($x_1 \le 2,\ x_2 \ge 2$). Com $x_2 = 2$: $3x_1 \le 3 \Rightarrow x_1 \le 1$. $\bar{x} = (1;\,2)$, $\bar{z} = 35 + 140 = 175$, inteira e $175 > 140$ → **poda (O)**, **$z^* = 175$**.
>
> Lista vazia → **ótimo $(1;\,2)$, $z = 175$** ✔. Foram necessários **5 nós** (R, A, B, C, D).
>
> ```mermaid
> graph TD
>     R["R<br>z̄ = 182<br>(2,4; 1,4)"]
>     A["A<br>z̄ = 180<br>(2; 1,57)"]
>     B["B<br>inviável (I)"]
>     C["C<br>z = 140, (2; 1)<br>(O)"]
>     D["D<br>z = 175, (1; 2)<br>(O) ÓTIMO"]
>     R -- "x1 ≤ 2" --> A
>     R -- "x1 ≥ 3" --> B
>     A -- "x2 ≤ 1" --> C
>     A -- "x2 ≥ 2" --> D
> ```

---

## Exercício 3 — Ordem de exploração

Refaça o [[03 - Exemplo do Slide Passo a Passo|exemplo da aula]] usando **busca em profundidade** com o ramo "$\ge$" primeiro. Algum nó é podado por qualidade?

> [!example]- Resolução
> Busca em profundidade = sempre desce no filho mais recente; ramo "$\ge$" primeiro.
>
> 1. **R:** $\bar{z} = 39$, (1,86; 0) → filhos $x_1 \ge 2$ e $x_1 \le 1$. Vai primeiro no $\ge$.
> 2. **A** ($x_1 \ge 2$): inviável → **(I)**. Volta e vai em B.
> 3. **B** ($x_1 \le 1$): $\bar{z} = 37{,}5$, (1; 1,5) → filhos $x_2 \ge 2$ (D) e $x_2 \le 1$ (C). Vai primeiro em D.
> 4. **D** ($x_2 \ge 2$): $\bar{z} = 37$, (0,71; 2) → filhos $x_1 \ge 1$ (F) e $x_1 \le 0$ (E). Vai em F.
> 5. **F** ($x_1 \ge 1$): inviável → **(I)**.
> 6. **E** ($x_1 \le 0$): $\bar{z} = 35{,}75$, (0; 3,25) → filhos $x_2 \ge 4$ (H) e $x_2 \le 3$ (G). Vai em H.
> 7. **H** ($x_2 \ge 4$): inviável → **(I)**.
> 8. **G** ($x_2 \le 3$): (0; 3), $z = 33$ inteira → **(O)**, incumbente $z^* = 33$.
> 9. **C** ($x_1 \le 1,\ x_2 \le 1$): $\bar{z} = 32 \le z^* = 33$ → **poda por qualidade (Q)**!
>
> **Sim:** o nó **C** é podado por qualidade. Na ordem do slide, C virava incumbente (32) e depois era superado; aqui, como achamos 33 antes, C é descartado direto. A árvore tem os mesmos nós, mas a decisão em C muda.

---

## Exercício 4 — Cortes

Mostre que $2x_1 + x_2 \le 3$ é satisfeita por todos os pontos inteiros viáveis do exemplo da aula.

> [!example]- Resolução
> Os 6 pontos inteiros viáveis de $7x_1 + 4x_2 \le 13$:
>
> | Ponto | (0;0) | (0;1) | (0;2) | (0;3) | (1;0) | (1;1) |
> |---|---|---|---|---|---|---|
> | $2x_1 + x_2$ | 0 | 1 | 2 | 3 | 2 | 3 |
>
> Todos dão $\le 3$ ✔. Mas o corte elimina as soluções fracionárias (1,86; 0) → 3,72 e (1; 1,5) → 3,5.
>
> **De onde ele vem (Chvátal–Gomory):** de $7x_1 + 4x_2 \le 13$ e $4x_2 \ge 0$ sai $x_1 \le 13/7 \Rightarrow x_1 \le 1$ (corte 1). Somando a original com o corte 1 e dividindo por 4: $2x_1 + x_2 \le 3{,}5$, e arredondando o lado direito (tudo inteiro) → $2x_1 + x_2 \le 3$ (corte 2). Com esses dois cortes, o PL já devolve direto o ótimo inteiro (0; 3), sem ramificar — é a ideia do **branch-and-cut**.

---

> [!note] Exercício 5 (modelagem de depósitos)
> É de modelagem com variáveis binárias (custo fixo), não de Branch and Bound — fica fora desta pasta.
