Uma maquina de estado e uma maquina cujo estado atual nao depende somente das saidas anteriores ,e sim do historico de saidas anteriores, geralmente usamos flipflops pra armazenar esse historico.

Estrutura geral de uma maquina sequencial sincrona: 

![[Pasted image 20251122090618.png]]

(a) Variaveis de entrada , exemplo x1,x2,x3....

Cada variavel vale exatamente 1 ou 0.
como existem l entradas , o numero total de combinacoes possiveis podem ser : p = 2^l
ex: se l =2 , I=(00,01,10,11)

(b)Saidas : {z1,z2,.....,zm}

Tambem binarias e o numero padrao de saidas e q=2^M
 
(c) Elementos de memória / variáveis de estado**

A máquina possui k elementos de memória.

Os valores armazenados neles são:

{y1,y2,...,yk}\{y_1, y_2, ..., y_k\}{y1​,y2​,...,yk​}

A combinação desses k bits define o:

Estado atual da máquina.
Como há k bits, existem:
n=2kn = 2^kn=2k
possíveis estados:
S={S1,S2,...,Sn}

(d)Circuito combinacional: 
Recebe: 
Entradas externas , estados atuais.
Produs:
Saidas (Z).
Proximos valores da memoria(Y).
Os valores **Y** serão carregados para os flip-flops no próximo pulso de clock ⇒ viram o novo estado

Sincronizacao :
	O sistema e sincrono, ou seja os flipflops d mudam de estado apenas com um pulso de clock.

Tabela de transicao de estados: 
	E uma tabela com p colunas e n linhas 
	p:cada simbolo de entrada.
	n: cada estado.
	cada celula indica:
		a: saida produzida.
		o: proximo estado.
		Proximo estado  = f(estado atual, entrada).
		Saida = g(estado atual,entrada).
	