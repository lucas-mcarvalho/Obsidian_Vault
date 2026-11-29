---
tags: [pesquisa-operacional, PLI, branch-and-bound]
fonte: "Slides Prof. Warley Gramacho — Programação Linear Inteira (UFT, 2026)"
---

# Branch and Bound — Índice de estudo

> [!info] Ordem sugerida de leitura
> 1. [[01 - Fundamentos (PLI e Relaxação Linear)]] — o que é PLI e por que a relaxação linear é a peça central.
> 2. [[02 - O Método Branch and Bound Passo a Passo]] — a ideia, os limitantes, os 3 critérios de poda e o algoritmo.
> 3. [[03 - Exemplo do Slide Passo a Passo]] — o exemplo `max 21x1 + 11x2` resolvido nó por nó (R → H).
> 4. [[04 - Exercícios Resolvidos]] — exercícios do fim da aula, com resolução escondida para você tentar antes.

Pré-requisito: saber resolver um PL (graficamente ou pelo [[Metodo Simplex]]).

---

## Cola rápida (para revisar antes da prova)

**Ideia:** resolver a *relaxação linear* (o PL sem exigir inteiros). Se der fracionário, **dividir** (branch) o problema em dois e usar o valor das relaxações como **limite** (bound) para descartar ramos inteiros sem explorá-los.

**Ramificação** numa variável fracionária $\bar{x}_j$:

$$
x_j \le \lfloor \bar{x}_j \rfloor \qquad \text{ou} \qquad x_j \ge \lceil \bar{x}_j \rceil
$$

**Limitantes (maximização):**

$$
\underbrace{z^*}_{\text{incumbente}} \;\le\; z_{\text{ótimo}} \;\le\; \max_{\text{nós abertos}} \bar{z}
\qquad\qquad
\text{gap} = \frac{\text{limitante} - z^*}{\text{limitante}}
$$

**Critérios de poda (um nó para de ser ramificado quando):**

| Sigla   | Nome          | Quando acontece                                              |
| ------- | ------------- | ------------------------------------------------------------ |
| **(I)** | Inviabilidade | a relaxação do nó não tem solução                            |
| **(O)** | Otimalidade   | a solução da relaxação já é inteira → candidata a incumbente |
| **(Q)** | Qualidade     | $\bar{z} \le z^*$ → o ramo não pode superar o que já temos   |

**Na minimização** tudo inverte: a relaxação dá um limitante **inferior**, e poda (Q) quando $\bar{z} \ge z^*$.

**Exemplo do slide:** `max z = 21x1 + 11x2`, `7x1 + 4x2 ≤ 13` → raiz $\bar{z} = 39$ em $(1{,}86;\,0)$, ótimo inteiro **$z = 33$ em $(0;\,3)$**, 9 PLs resolvidos.

![[BB-s25-arvore.png]]
