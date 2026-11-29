
Como o risc-v resolve:
	Salva o endereco da instrucao de causou o problema em um registrador especial chamado SEPC(Supervision exception Progam Counter)
	Salva o codigo numerico indicando o motivo do erro , em outro registrador chamado Scause.
O problema disso e que o registrador gasta tempo de execucao lendo o registrador e depois verificando qual o erro para resolver.
Um metodo que faz isso se tornar mais rapido seria:
	Interrupcao vetorizada:
			O processador define um endereco base que chamamos de tabela de vetores.
			 E cada erro que occore recebe um endereco base que chamamos de distancia ou deslocamento , o slide cita dois exemplos:
						 Código de operação indefinido 00 0100 0000
						 Mau funcionamento de hardware: 01 1000 0000 2
			Entao dessa forma o hardware pula automaticamente para esse endereco de memoria, com endereco_base+deslocamento.
			dessa forma o erro de opcode cai em um endereco diferente de um erro de hardware.
			Como nesses enderecos de destino nao tem muita coisa ele coloca la pequenas instrucoes que ja lidam com o erro ali mesmo ou uma funcao de jump que ja leva para o manipulador real para resolver aquele erro especifico.
[[Handler]]


Como funciona o tratamento de excecoes durante um pipeline:
	Se ele receber uma excessao em qualquer estagio ex : id,ex, o processador descarta todas as instrucoes(flush) que vieram com ela e antes dela ,mas permite que as instrucoes mais antigas terminem , por exemplo as instrucoes com mem,wb.

Aqui está o detalhamento de como esse processo de "reinicialização" da instrução funciona no hardware:

![[Pasted image 20260501143649.png]]
