
O pipeline possui 5 estagios:

If(Instruction-fecht) Busca a instrucao.
Id(Decode)Decodifica e le os registradores.
Ex(Execute) Faz o calculo de endereco.
Mem(Memory)Acessa a memoria.
Wb(Write Back) Escreve o resultado.

Todas as intrucoes passam por esses estagios, mas varias instrucoes estao sendo executadas e estao em estagios diferentes.

![[Pasted image 20260428105746.png]]
[[Deteccao de forwarding]]
