Se o processador tem 4 instrucoes ao mesmo tempo para rodar , quem decide qual instrucao vai rodar sem conflito?, para isso existem 2 filosofias:
	 Emissão Múltipla Estática (Static Multiple Issue): 
	 Ele manda o trabalho para o software e transforma as instrucoes que nao dependem umas das outras em slots de emissao que irao rodar juntos ,ele e quem detecta e evita os harzards.
	 **Emissão Múltipla Dinâmica (Dynamic Multiple Issue):** O trabalho duro fica no **hardware**:
		 O processador analisa o fluxo em tempo real de milisegundo a milisegundo e escolhe na hora quais instrucoes ele vai emitir a cada ciclo de clock. O compilador pode ate ajudar a reordenar o codigo, mas quem define e o hardware.
		 
Para manter todas essas vias ocupadas, o processador não pode ficar esperando. Ele usa a **Especulação**, que é basicamente "dar um palpite" sobre o que fazer e começar a executar a operação o mais rápido possível.

- **A Regra do Jogo:** O processador chuta, faz o trabalho e depois verifica se o palpite estava certo. Se acertou, a operação já está concluída e ele ganhou muito tempo. Se errou, ele precisa voltar atrás (fazer um _rollback_), jogar o trabalho no lixo e fazer a coisa certa.
    
- **Exemplos Clássicos:** Especular sobre o resultado de um _branch_ (desvio) ou especular que carregar um dado da memória (_load_) não vai dar conflito com uma gravação pendente.
    
- **Quem Especula?**
    
    - **O Compilador (Software):** Pode reordenar as instruções (ex: colocar um _load_ antes do _branch_) e adicionar instruções de "correção" caso o palpite dê errado.
        
    - **O Hardware:** Pode adiantar a execução de instruções e segurar (armazenar em buffer) os resultados temporariamente até ter certeza de que eles são realmente necessários. Se o palpite for incorreto, ele simplesmente esvazia (dá _flush_) nesses buffers.
	
	Oque acontece se a CPU chutar a instrucao errada?, existem duas 
	
	solucoes para isso:
			Solucao estatica: A arquitetura precisa adicionar suporte para adiar essa excessao avisando o sistema apenas se o progama de fato chegar aquela instrucao.
			Solucao dinamica: O hardware segura a exceção no buffer temporário. O erro só é acionado de verdade se e quando a instrução especulada for confirmada para conclusão (_commit_). Se o palpite estava errado e a instrução for descartada, a exceção é apagada junto com ela.
			