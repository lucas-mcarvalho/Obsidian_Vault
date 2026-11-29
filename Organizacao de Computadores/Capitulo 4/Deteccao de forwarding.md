Funciona em dois estagios:
	Primeiro verifica se os registradores de Id/ResgisterMen1 e Id/RegisterMen2 sao iguais aos registradores de destino![[Pasted image 20260430104940.png]]

Para ter certeza verificamos se a instrucao realmente escreve em um registrador , por exemplo se for uma instrucao de branch ou se escrever no registrador x0, sabemos que nao escreve nada pois o registrador x0 e fixo e ele possui o valor x0. Portanto nao lanca um forwarding.
[[Diagrama de ciclos de clocks]]
