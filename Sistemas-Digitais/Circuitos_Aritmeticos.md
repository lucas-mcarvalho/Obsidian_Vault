

Somadores :
	E uma soma ,sua saida e uma soma ,ele possui um carry in e um carry out .
		Carry-in : Vai um na soma.
		Carry-out : Vem um na soma.
		Xor : e verdadeiro se e somente se o numero de verdades for impar.
	Meio somador: 
		Ele possui somente uma saida que o carry-in e a sum.
	     Ele na consegue fazer o carry-out.
	  Somador Completo:(HALF ADLER):
		  Ele possui as saidas sum e o carry-out.
	   Temos tambem o Riple carry Adder :
		   O somador maior que soma numeros maiores , conectamos n bits aos somadores maiores , e eles ficam em uma corrente ou cascada.
		   - `Carry-out` (saída de "vai-um") do primeiro somador é conectado diretamente no `Carry-in` (entrada de "vem-um") do segundo somador.
		   - O `Carry-out` do segundo é conectado no `Carry-in` do terceiro, e assim por diante.
		   - Isso cria o efeito de "propagação" ou "ondulação" (o _ripple_ do nome em inglês).

- **O Problema (de novo):** A grande desvantagem desse design é a velocidade. O último somador (o mais à esquerda) não pode calcular seu resultado final até que o "vai-um" tenha se propagado por todos os somadores anteriores. Se tivermos um somador de 64 bits, o 64º bit precisa esperar o 63º, que espera o 62º, e assim por diante. Esse atraso acumulado torna o Ripple-Carry Adder lento para números muito grandes, o que justifica a busca por "somadores de alta velocidade" mencionados no início do texto.

Subtracao :
  Usamos a soma pra resolver o problema de subtracao .
	  Complemento de 1 :
	    - **O que é?** É a forma mais simples de complemento.
              **Como calcular (a regra fácil):** Simplesmente **inverta todos os bits** do número. Onde for `0`, vira `1`. Onde for `1`, vira `0`.    

      
     Complemento de 2
- **O que é?** Este é o método **mais importante e mais usado** em praticamente todos os computadores modernos para realizar subtrações e representar números negativos.
    
- **Como calcular (a regra fácil):** É um processo de dois passos:
    
    1. Primeiro, calcule o **Complemento de 1** do número (inverta todos os bits).
        
    2. Depois, **some 1** ao resultado.
[[CMOS]]
[[Tempo de propagacao]]
[[ULA]]