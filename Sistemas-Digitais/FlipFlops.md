![[Pasted image 20251115154854.png]]
Esse flipflop resolve o problema de race condition , ou seja quando eu mando uma entrada pra logica combinacional resolver ela resolve mas nao manda uma nova ,exemplo se o clock for igual a um o primeiro flipflop que e chamado de escravo ele ativa e manda o sinal pra o proximo flipflop ,mas como o mestre possui clock =0 ,ele nao muda.

![[Pasted image 20251115155609.png]]
	Esse flipflop apenas aplica a logica do latch jk e adiciona duas novas entradas que sao a Set e a clear ,que servem pra reiniciar o estado do circuito ,ou seja apagar a memoria atual dele ,isso e muito util em contadores e registradores.![[Pasted image 20251115155924.png]]
 O texto fala sobre um erro comum que acontece nos flipflops jk ,pois se houver um ruido ele simplesmente armazena ele no estado atual ou seja no y ou y barrado.