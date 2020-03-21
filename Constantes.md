Valores fixos definidos no game 


## Controles ##

as entradas de teclas são capturadas pelo objeto global `obj_input` (Singleton), intepretando e traduzindo as teclas precionadas para controles mais especificos de acordo com o estado de jogo (Finite State Machine),
podendo futuramente serem alteradas dinamicamente pelo jogador.

## Em Seleção de Idioma ## 
Tecla | Descrição | 
----- | :-------- | 
`[A]` `[←]` | Seleção Português | 
`[D]` `[→]` | Seleção Inglês | 

## Em Intro ##
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` | Seleção de Idioma | 
`[ENTER]` | Pular entrada |

### Em Menu ### 
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` | Anteceder estado de jogo | 
`[W]` `[↑]` | Seleção para cima | 
`[S]` `[↓]` | Seleção para baixo | 
`[A]` `[←]` | Anterior | 
`[D]` `[→]` `[ENTER]` | Próximo | 

## Em Jogo ##
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` | Seleção Menu Principal | 
`[W]` `[↑]` | Olhar Cima | 
`[S]` `[↓]` | Olhar Baixo | 
`[A]` `[←]` | Movimentar Esquerda | 
`[D]` `[→]` | Movimentar Direita | 
`[ESPACO]` | Movimentar Pulo | 
`[SHIFT]` | Movimentar Corrida | 
`[Q]` `[E]` | Alterar Interação Principal | 
`[F]` | Interação Principal |
`[G]` | Interação Secundária |



## Eventos Locais ## 
Constante | Valor | Descrição | 
--------- | ----- | :-------- |
init | 0 | Quando for alterado estado de maquina 
<br> | 1 | |
<br> | 2 | |
<br> | 3 | |
<br> | 4 | |
<br> | 5 | |
<br> | 6 | |
<br> | 7 | |
<br> | 8 | |
<br> | 9 | |
<br> | 10 | |
<br> | 11 | |
<br> | 12 | |
<br> | 13 | |
<br> | 14 | |
game_start | 15 | Inicio do jogo |


