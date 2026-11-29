---
tags: [pesquisa-operacional, PLI, relaxacao-linear]
---

# 01 — Fundamentos: PLI e Relaxação Linear

← [[00 - Índice Branch and Bound]] · Próximo: [[02 - O Método Branch and Bound Passo a Passo]]

## 1. O que é Programação Linear Inteira

É um PL comum (objetivo e restrições **lineares**), mas com a exigência extra de que algumas variáveis sejam **inteiras**.

| Tipo | O que é inteiro | Exemplo |
|---|---|---|
| **PLI** | todas as variáveis | $x_1, x_2 \in \mathbb{Z}_+$ |
| **PLIM** (mista) | só parte delas | $x_1 \in \mathbb{Z}_+,\ x_2 \in \mathbb{R}_+$ |
| **PLB** (binária, 0–1) | todas só valem 0 ou 1 | $y_1, y_2 \in \{0,1\}$ |

> [!question] Por que não testar todas as combinações?
> Com $n$ variáveis binárias existem $2^n$ combinações. Com $n = 70$, mesmo avaliando 1 bilhão por segundo, levaria ~37 mil anos. A PLI é **NP-difícil**, então precisamos de métodos inteligentes que **evitem** olhar a maioria das soluções. O Branch and Bound é um deles (método **exato**: garante o ótimo).

## 2. Relaxação linear — a peça central

A **relaxação linear** de um PLI é o mesmo problema **sem** a exigência de integralidade:

$$
\text{(PLI)}\;\; \max c^T x \;\; \text{s.a. } Ax \le b,\; x \in \mathbb{Z}^n_+
\qquad\longrightarrow\qquad
\text{(PL relaxado)}\;\; \max c^T x \;\; \text{s.a. } Ax \le b,\; x \in \mathbb{R}^n_+
$$

![[BB-s05-relaxacao.png]]

### Por que ela é tão útil?

Toda solução inteira viável **também** é viável no PL relaxado (o relaxado tem *mais* pontos). Então o melhor valor do relaxado nunca é pior que o do inteiro:

$$
\textbf{Maximização: } z_{PLI} \le z_{PL} \qquad\qquad \textbf{Minimização: } z_{PLI} \ge z_{PL}
$$

Disso saem as **duas regras** que o Branch and Bound usa o tempo todo:

1. **A relaxação dá um limitante** — na maximização, um *limitante superior* (upper bound): "nenhuma solução inteira daqui vai passar de $\bar{z}$".
2. **Se a solução da relaxação já for inteira, ela é ótima para o PLI** — porque ela atinge o limite máximo possível.

> [!tip] Notação usada no resto das notas
> - $\bar{x}$, $\bar{z}$ (com barra): solução e valor da **relaxação** de um nó.
> - $x^*$, $z^*$ (com estrela): **incumbente** = melhor solução **inteira** achada até agora.

## 3. Arredondar não basta

Exemplo do slide: `max z = 35x1 + 70x2`, `3x1 + 7x2 ≤ 17`, `14x1 − 11x2 ≤ 18,2`, inteiros.

| Ponto | O que é | $z$ |
|---|---|---|
| $(2{,}4;\ 1{,}4)$ | ótimo do PL relaxado | 182 |
| $(2;\ 1)$ | arredondado para baixo | 140 |
| $(2;\ 2)$, $(3;\ 1)$ | outros arredondamentos | **inviáveis** |
| $(1;\ 2)$ | ótimo inteiro de verdade | **175** |

![[BB-s08-arredondar.png]]

Conclusões:
- Arredondar pode dar um ponto **inviável** ou **bem pior** que o ótimo (140 vs 175).
- O ótimo inteiro pode estar **longe** do ótimo do PL.
- Mas a relação $175 \le 182$ vale sempre: **a relaxação limita o PLI**.

Por isso precisamos de um método sistemático → [[02 - O Método Branch and Bound Passo a Passo]].
