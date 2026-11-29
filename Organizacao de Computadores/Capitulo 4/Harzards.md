Sao problemas que impedem a execucao da instrucao continuar, eles tem tres tipos:
	Estrutural:Falta de recurso.
	Dados: Depende do resultado da operacao anterior 
	Controle: Depende da branch.

Uma maneira de resolver o stall de harzard de dados e ao inves de pegar o resultado do registrador ,pegar direto da ula, pode evitar o stall na maioria dos casos.

Nem sempre e possivel resolver ,por isso outra maneira mais inteligente seria calcular outra instrucao enquanto aquela ainda esta calculando. Assim o pipeline tem tempo para terminar a instrucao.

Um problema no harzard de controle da branch, e que ele pode ficar preso ,ex:
beq x1, x2, label.

Ele vai ficar muito tempo esperando o resultado de x1, x2, gerando um stall, para resolver isso os engenheiro calculam a probabilidade do salto ,e assumem um valor antes de terminar a operacao com base no historico das operacoes anteriores, depois verifica se o resultado esta correto , se nao estiver correto ,descarta tudo.
[[Harzard de load use]]

