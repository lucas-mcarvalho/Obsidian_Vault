Pipeline mais profundo(Deeper pipeline):
	Ao inves de usar apenas 5 estagios ,usamos 14 como no i7 ou ate 31 como no antigo pentium ,pois como temos processos que acabam mais rapido, fazemos eles fazer mais trabalho ou seja, antes um processo fazia meio processo ,agora ele faz 2 processos ao mesmo tempo, isso aumente o ciclo de clock e a frequencia do cpu, o unico problema disso que temos seria o harzard de controle ,quando temos que prever um branch ,ex prevemos o branch 31 mas ele estava incorreto ,entao descartamos todas as instrucoes anteriores a ele.
	Para melhorar ainda mais usamos a emissao multipla(Multiple Issue):
		Onde duplicamos a esteira de instrucoes para ter mais de um caminho para um unico ciclo de clock, para tornar o deeper pipeline mais eficiente.
	![[Pasted image 20260501150303.png]]
