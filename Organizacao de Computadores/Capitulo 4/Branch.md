### . Reduzindo o Atraso de Branch (Slides 35 a 37)

- **O Problema Inicial:** Em um design ingênuo, o processador só descobriria se o branch seria tomado ou não lá no estágio MEM (acesso à memória). Se o desvio acontecesse, ele teria que jogar fora (fazer um _flush_) todas as instruções erradas que já tinham entrado no pipeline (estágios IF, ID e EX), perdendo muito tempo.
    
- **A Solução de Hardware:** Para reduzir essa penalidade, o design propõe mover o hardware que calcula o endereço de destino (o somador) e o hardware que compara os registradores (para ver se a condição do branch é verdadeira) mais para o "início" do processador, colocando-os no estágio **ID (Decodificação)**.
    
- **O Resultado:** Com isso, o processador descobre o resultado do branch muito mais cedo. Os diagramas (Clock 3 e 4) mostram que, se o branch for tomado, apenas uma instrução incorreta (a que acabou de entrar no IF) precisa ser descartada (`IF.Flush`), resultando em uma penalidade de apenas **1 ciclo** de clock (uma única bolha/nop inserida).
    

### 2. Previsão de Branch Dinâmico (Slide 38)

- Mesmo a penalidade de 1 ciclo é muito alta para processadores modernos (superescalares e com pipelines profundos). A solução é "tentar adivinhar" o futuro.
    
- O processador usa um **Buffer de previsão de branch** (ou tabela de histórico), que é uma memória cache indexada pelos endereços das instruções de desvio mais recentes. Essa tabela anota se o último branch foi "tomado" ou "não tomado".
    
- Ao encontrar um branch, o processador olha nessa tabela e simplesmente "chuta" que o comportamento será o mesmo da última vez, começando a buscar as instruções imediatamente baseando-se nessa previsão. Se ele errar, ele sofre a penalidade: limpa o pipeline e inverte a anotação na tabela.
    

### 3. A Falha do Preditor de 1 Bit (Slide 39)

- O modelo mais simples de previsão guarda apenas **1 bit** de histórico (0 para não tomado, 1 para tomado).
    
- O slide mostra que esse modelo falha gravemente em cenários comuns da programação, como **loops aninhados** (um laço `for` dentro de outro laço `for`).
    
- Nesse cenário, o preditor de 1 bit erra duas vezes seguidas:
    
    1. Ao final da última iteração do loop interno (ele prevê que o loop vai repetir porque repetiu antes, mas na verdade o loop acabou de terminar).
        
    2. Na primeira iteração da _próxima_ execução do loop interno (ele prevê que não vai entrar no loop porque a última ação foi sair, mas na verdade ele deveria entrar).
        

### 4. O Preditor de 2 Bits (Slide 40)

- Para consertar a falha do preditor de 1 bit, os processadores utilizam um **preditor de 2 bits**.
    
- A lógica fundamental muda para: **a previsão só muda de lado se o processador errar duas vezes consecutivas**.
    
- Isso cria uma máquina com quatro estados possíveis: _Fortemente Tomado_, _Fracamente Tomado_, _Fracamente Não Tomado_ e _Fortemente Não Tomado_. Isso dá estabilidade à previsão, resolvendo perfeitamente o problema dos loops aninhados do slide anterior.
    

### 5. Calculando o Alvo do Branch - BTB (Slide 41)

- **O último obstáculo:** Acertar a previsão se o branch vai acontecer ou não resolve metade do problema. O processador ainda precisa calcular o endereço matemático de **para onde** ele vai pular. O cálculo de endereço (mesmo antecipado para o estágio ID) ainda consome 1 ciclo de clock.
    
- **A Solução Final (Branch Target Buffer):** O processador adiciona um cache especial (o Buffer de Destino de Branch) que guarda não apenas a previsão, mas também o endereço exato para onde aquele branch pulou da última vez.
    
- Assim, quando o processador busca a instrução (IF) e reconhece que é um branch, ele checa esse buffer. Se a previsão indicar "tomado", o endereço já está pronto para uso e o processador começa a buscar a próxima instrução correta imediatamente, reduzindo a penalidade de desvio a **zero**.