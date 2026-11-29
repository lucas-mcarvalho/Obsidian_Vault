---
tags: [pesquisa-operacional, PLI, branch-and-bound]
---

# 02 — O Método Branch and Bound Passo a Passo

← [[01 - Fundamentos (PLI e Relaxação Linear)]] · Próximo: [[03 - Exemplo do Slide Passo a Passo]]

O nome já resume o método:
- **Branch** (ramificar): dividir o problema em subproblemas menores.
- **Bound** (limitar): usar o valor da relaxação de cada subproblema como limite para **descartar** ramos inteiros sem explorá-los.

É um "dividir para conquistar" guiado pela [[01 - Fundamentos (PLI e Relaxação Linear)#2. Relaxação linear — a peça central|relaxação linear]]. Os subproblemas formam uma **árvore**, e **cada nó da árvore é um PL**.

---

## Passo 1 — Resolver a relaxação do problema original (nó raiz)

Tire a exigência de inteiros e resolva o PL (gráfico ou Simplex).
- Se a solução já for **inteira** → acabou, ela é ótima.
- Se tiver alguma variável **fracionária** → vá para o passo 2.

## Passo 2 — Ramificar (branch) numa variável fracionária

Escolha uma variável com valor fracionário, por exemplo $\bar{x}_1 = 1{,}86$. Crie **dois** subproblemas, cada um com uma restrição nova:

$$
\text{Ramo esquerdo: } x_1 \le \lfloor 1{,}86 \rfloor = 1
\qquad\qquad
\text{Ramo direito: } x_1 \ge \lceil 1{,}86 \rceil = 2
$$

> [!important] Por que nenhuma solução inteira se perde?
> A única coisa excluída é a faixa $1 < x_1 < 2$, e **não existe inteiro nessa faixa**. Todo ponto inteiro do problema original continua em um dos dois filhos. E a solução fracionária atual ($x_1 = 1{,}86$) é eliminada dos dois.

![[BB-s11-ideia.png]]

## Passo 3 — Usar os limitantes (bound)

Durante a busca, guardamos dois números (pensando em **maximização**):

| Limitante | O que é | Comportamento |
|---|---|---|
| **Superior** ($\bar{z}$ de um nó) | valor da relaxação daquele nó. Nenhuma solução inteira desse ramo é melhor que $\bar{z}$ | só **desce** conforme a árvore cresce |
| **Inferior** ($z^*$, incumbente) | melhor solução **inteira** encontrada até agora | só **sobe** |

$$
z^* \;\le\; z_{\text{ótimo}} \;\le\; \max_{\text{nós abertos}} \bar{z}
$$

A diferença relativa entre os dois é o **gap**:

$$
\text{gap} = \frac{\text{limitante superior} - z^*}{\text{limitante superior}}
$$

Quando o gap chega a **0**, a incumbente é ótima. Resolvedores (GLPK, Gurobi…) mostram o gap e podem parar quando ele fica pequeno (ex.: 1%).

![[BB-s12-limitantes.png]]

## Passo 4 — Podar nós (os 3 critérios)

Um nó é **podado** (não é mais ramificado) quando:

> [!danger] (I) Inviabilidade
> A relaxação do nó **não tem solução**. Se nem o contínuo tem solução, o inteiro também não tem.

> [!success] (O) Otimalidade
> A solução da relaxação do nó **já é inteira**. Ramificar não melhoraria nada (ela já é a melhor daquele ramo). Se for melhor que a incumbente, **vira a nova incumbente**.

> [!warning] (Q) Qualidade
> O limitante do nó **não supera** a incumbente: $\bar{z} \le z^*$ (maximização). Mesmo a melhor solução possível naquele ramo não ganha da que já temos.

Um nó podado tem todas as suas soluções **implicitamente enumeradas**: sabemos que nenhuma delas melhora a incumbente, sem precisar olhar uma por uma. **É isso que torna o método rápido.**

![[BB-s13-poda.png]]

## Passo 5 — O algoritmo completo (maximização)

```text
1. Coloque o problema original na lista L de nós abertos; faça z* ← −∞.
2. Enquanto L não estiver vazia:
   2.1 retire um nó P de L e resolva sua relaxação → (x̄, z̄)
   2.2 se for inviável                → poda (I)
   2.3 se z̄ ≤ z*                      → poda (Q)
   2.4 se x̄ for inteira               → z* ← z̄, x* ← x̄; poda (O)
   2.5 senão, escolha x_j fracionária e insira em L os dois filhos:
           P ∩ { x_j ≤ ⌊x̄_j⌋ }   e   P ∩ { x_j ≥ ⌈x̄_j⌉ }
3. Retorne x*  (se z* = −∞, o PLI é inviável).
```

> [!note] Repare na ordem dos testes
> (Q) vem **antes** de (O): se um nó tem solução inteira mas $\bar{z} \le z^*$, ele é podado por qualidade e **não** troca a incumbente.

![[BB-s14-algoritmo.png]]

### Fluxo de decisão de cada nó

```mermaid
flowchart TD
    A["Retira um nó da lista e resolve a relaxação"] --> B{"Inviável?"}
    B -- sim --> I["Poda (I)"]
    B -- não --> C{"z̄ ≤ z* ?"}
    C -- sim --> Q["Poda (Q)"]
    C -- não --> D{"x̄ é inteira?"}
    D -- sim --> O["Nova incumbente z* = z̄ e poda (O)"]
    D -- não --> E["Escolhe x_j fracionária e cria 2 filhos:<br>x_j ≤ ⌊x̄_j⌋ e x_j ≥ ⌈x̄_j⌉"]
    E --> A
```

## Passo 6 — As duas escolhas em aberto

O algoritmo não diz **qual nó** explorar nem **qual variável** ramificar. Isso não muda o resultado final (sempre acha o ótimo), mas muda **quantos PLs** você resolve.

**Escolha do nó:**
- **Profundidade (DFS):** desce até o fim de um ramo. Acha incumbentes cedo e usa pouca memória.
- **Largura (BFS):** resolve nível por nível (é o que o slide faz no exemplo).
- **Melhor limitante:** explora o nó aberto de maior $\bar{z}$. Tende a resolver menos nós.

**Escolha da variável:**
- a **mais fracionária** (parte decimal mais perto de 0,5);
- a de **maior impacto** estimado no objetivo.

Em problemas grandes, boas escolhas reduzem a árvore em ordens de grandeza; a **poda por qualidade** é o que torna o método viável na prática.

---

## Versão para minimização (o que inverte)

| | Maximização | Minimização |
|---|---|---|
| Relaxação dá | limitante **superior** | limitante **inferior** |
| Incumbente inicial | $z^* = -\infty$ | $z^* = +\infty$ |
| Poda (Q) quando | $\bar{z} \le z^*$ | $\bar{z} \ge z^*$ |
| Nova incumbente se | $\bar{z} > z^*$ | $\bar{z} < z^*$ |

Agora veja tudo isso funcionando: [[03 - Exemplo do Slide Passo a Passo]].
