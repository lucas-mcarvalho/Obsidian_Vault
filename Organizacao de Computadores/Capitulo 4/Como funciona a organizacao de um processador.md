O numero de instrucoes que um progama deve executar depende do tipo de isa(Arquitetura, ex:risc-v) e do compilador , um mesmo progama pode ter 100 instrucoes ou 200 depende do compilador.

IPC(Instrucion per Cycle).

![[Pasted image 20260428102740.png]]



A execucao de instrucoes funciona na seguinte ordem:
(fecth-decode-execute-memory-write-back) Datapath.
O PC(Progam counter) Passa a intrucao ,depois a cpu pega a instrucao , passa para memoria ,e em seguida passa por um multiplexador e volta pra cpu para decidir o tipo de instrucao ,ex: aritmetica,Load/Store,Branch.

0: Baixa tensao.
1: Alta tensao.

1 fio = 1 bit.
Varios fios = barramento.


Registrador com controle de escrita:
	So atualiza se chegar o clock: 
		Ex: Write: 0 nao muda.
			Write: 1 muda.


Se algo demorar muito em um caminho , por exemplo  , a instrucao demorar muito no execute, temos um tempo de clock alto ,entao isso e chamado caminho critico.

Analisando os estagios:
	Pc = Pc+4 , ele guarda o endereco atual ,vai ate a memoria e busca a instrucao ,depois volta e soma+4 ,pois cada instrucao possui 4 bytes.
	Depois ele vai vai ler 2 registradores , executar a operacao na ula e depois salvar em um registrador , e depois :
		![[Pasted image 20260428104159.png|333]]


Existe um sinal chamado alu controll, onde ele decide o tipo da operacao exata, por exemplo , o aluop diz que e aritmetica, o alucontroll diz que e soma.

![[Pasted image 20260428104837.png]]

O grande problema da cpu , e que ela tem que executar tudo isso sozinha , ou seja ,tudo em unico ciclo de clock. Isso deixa a cpu muito lenta.

Para resolver esse problema , os engenheiros criaram o pipeline, que executa varias instrucoes ao mesmo tempo. Isso gera mais vazao e mais instrucoes por tempo.

[[Como funciona o pipeline]]
