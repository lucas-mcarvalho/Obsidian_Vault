Latch SR: 
	O latch sr funciona como um interruptor ,que possui dois botoes:
		S(Set): Botao de ligar ,quando voce aperta o S ele vira 1. e a saida y vira 1.
		R(Reset) : Botao de desligar ,quando voce aperta ele desliga, ou seja o R vira 0 , e a saida vira 0.
		Memoria: Caso nao aperte nenhum dos botoes ele lembra do estado anterior ,e liga ou desliga automaticamente.
		![[Pasted image 20251115145326.png]]
	Nunca se pode apertar os dois ao mesmo tempo. Pois o resultado fica imprevisivel.
	![[Pasted image 20251115145544.png]]
	Essa tabela mostra oque acontece quando se liga o r ou s do latch dependendo do estado anterior(y).

Latch SR com clock :
   ![[Pasted image 20251115151610.png]]
    Agora ele possui uma entrada C que permite o R e o S ativar somente quando ele esta em um . Ou seja pense no C como um porteiro.
     Se ele estiver em 0 o circuito nao se ativa e tenta preservar o estado anterior,se estiver em 1 ele se ativa.


Latch T(Trigger) : 
		![[Pasted image 20251115151900.png]]
		Esse tipo de latch agora permite duas operacoes de inversao usando o T ,exemplo se o T=0 o latch mantem o estado atual ,se o T=1 o latch inverte o estado atual. Isso pode ser representado pela operacao Xor ou ou-exclusivo. C e o clock.
Latch JK:


![[Pasted image 20251115152659.png]]
		
Esse latch agora e derivado do latch SR com melhorias ,pois agora ele permite operacoes com apertar o s e o r ao mesmo tempo pra inverter o estado atual.Ele possui o J(Jak)funciona como o set , K(Killby)funciona como o reset e o C ,que funciona como o clock.

Latch D: 
![[Pasted image 20251115153228.png]]
O Latch D e o mais simples , pois ele vai gerar a saida igual a entrada ,exemplo se D = for 1 , o c=1 ,entao ele guarda a nova saida para 1, e se for 0  ? vice versa.

Agora imagine se fosse criar um circuito sequencial usando um latch JK ![[Pasted image 20251115153706.png]]
 Quando o clock esta em 1 , o j e o k passam a nova saida pra logica combinacional e logo em seguida a logica combinacional resolve e manda um novo j e k , entao qual seria o menor tempo possivel para que o clock esteja ativo e a saida nao mude tanto ? Para isso foi criado o flipflop mestre escravo que resolve esse problema.
 Esse problema e chamado de Race condition.