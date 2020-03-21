Foram seguidos aguns design patterns essenciais para melhor qualidade tecnica possivel do jogo, evitar ao maximo bugs,
e ter total aproveitamendo de recursos e desempenho durante a jogatina.


## Finite State Machine ##
o padrão comportamental maquina finita de estados, permite uma boa economia de de memória alêm de proporcionar o controle preciso das interações durante o gameplay,
não entrando em conflito recursos distintos


### Estados do Jogo ###
Constante | Descrição | 
--------- | :-------- |
`fsm_game.intro` | Cena de Introdução | 									
`fsm_game.menuMain` | Menu Principal/Pause|							
`fsm_game.menuOptions` | Menu de Opções |							
`fsm_game.menuGraphic` | Menu de Opções Gráficas|							
`fsm_game.menuAudio` | Menu de Opções de Áudio |			
`fsm_game.cutscene` | Cenas não Jogavéis |							
`fsm_game.play` | Em Jogo |	

### Estados do Jogador ### 
..breve...


## Singleton ##
O padrão criacional singleton permite com que uma e apenas uma instancia seja criada para objetos criticos para o funcionamento do game, mantendo um ponto de acesso global compartilhando os recursos com suas depedencias

Classe |  Descrição | 
------ |:--------- | 
`game` | objeto global principal | 
`audio` | controle de audio | 
`input` | controle de entradas | 
`player` | acesso ao jogador | 
`interface` | controle de GUI/Cameras | 

