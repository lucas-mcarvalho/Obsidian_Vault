A principal funcao de um registrador e manipular e armazenar informacoes binarias.
Construcao:
	Ele e composto por flipflops ,ou seja um registrador com n bits e composto por n flipflops e pode armazenar n bits de dados.
Operacoes do Registrador:
	Loading :
			Quando todos os bits sao carregados simultaneamente apos um pulso de clock.
	Clear :
		 Ela limpa a memoria basicamente, forcando todos os bits armazenados para zero .
		 E ela e uma entrada assincrona ou seja ,ela funciona independente do clock.
		 ![[Pasted image 20251116100156.png]]
		 Entradas: 
			  Load:
			  2 Estados: 
			   Primeiro: Permite armazenar os dados novos das entradas d0 a d3.
			   Segundo: Ignora os dados novos e mantem os valores atuais ,mesmo que o clock esteja pulsando.
			   