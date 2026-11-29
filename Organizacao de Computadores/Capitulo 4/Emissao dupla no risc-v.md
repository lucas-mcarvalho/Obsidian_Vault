O design exige que o processador busque duas instrucoes de uma so vez o pacote so pode ter uma instrucao de alu/branch ou calculo/desvio e uma de load/store, se o compilador nao conseguir colocar encontrar algum par , ele insere uma bolha no lugar para tapar o buraco.


O desenrolamento de Loop
	O problema de um loop normal e que ele perde muito tempo gerenciando o propio loop, por isso ele as vezes chega em um ipc de 1,25 sendo que a maquina aguenta ate 2 ipc.
	Para fazer isso ser otimizado ele pega 1 registrador para cada processo do pipeline, isso e chamado de (renomeação de registrador_ de software) o resultado disso e que o ipc sobre de 1,25 para 1,75.
	