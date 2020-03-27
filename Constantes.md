Valores fixos definidos no game 


## Controles ##

as entradas de teclas são capturadas pelo objeto global `obj_input` (Singleton), intepretando e traduzindo as teclas precionadas para controles mais especificos de acordo com o estado de jogo (Finite State Machine),
podendo futuramente serem alteradas dinamicamente pelo jogador.

### Em Seleção de Idioma ###
Tecla | Descrição | 
----- | :-------- | 
`[A]` `[←]` | Seleção Português | 
`[D]` `[→]` | Seleção Inglês | 
`[ENTER]` | Pular entrada |

### Em Intro ###
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` `[ENTER]` | Pular entrada |

### Em Menu ### 
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` | Anteceder estado de jogo | 
`[W]` `[↑]` | Seleção para cima | 
`[S]` `[↓]` | Seleção para baixo | 
`[A]` `[←]` | Anterior | 
`[D]` `[→]` `[ENTER]` | Próximo | 

### Em Jogo ###
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` | Seleção Menu Principal | 
`[W]` `[↑]` | Olhar Cima | 
`[S]` `[↓]` | Olhar Baixo | 
`[A]` `[←]` | Movimentar Esquerda | 
`[D]` `[→]` | Movimentar Direita | 
`[ESPACO]` | Movimentar Pulo | 
`[SHIFT]` | Movimentar Corrida | 
`[Q]` `[E]` | Alterar Interação | 
`[F]` `[ENTER]` | Interação Principal |

### Game Over ###
Tecla | Descrição | 
----- | :-------- | 
`[ENTER]` | Ir para os créditos |

### Creditos ###
Tecla | Descrição | 
----- | :-------- | 
`[ESC]` | Seleção Menu Principal |
`[ENTER]` | Avançar mais rapido |

## Eventos Locais ##
Constante | Valor | Descrição | 
--------- | ----- | :-------- |
`ev_init` | 0 | Iniciar Objeto
`ev_interact_use` | 1 | Iniciar Interação |
`ev_interact_down` | 2 | Desfazer Interação |
`ev_interact_switch` | 3 | Alterar Interação |
`ev_interact_message` | 4 | Menssagem Interação |
`ev_interact_broken` | 5 | Quebrar Interação |
<br> | 6 | |
<br> | 7 | |
<br> | 8 | |
<br> | 9 | |
<br> | 10 | |
<br> | 11 | |
<br> | 12 | |
<br> | 13 | |
<br> | 14 | |
`ev_game_start` | 15 | Iniciar jogo |

## Mundo do jogo ##
limites e valores impostos ao funcionamento do mapa do jogo

Constante | Valor | Descrição | 
--------- | ----- | :-------- |
`word.slop` |  -1 | Empurrado em px pelo chão por step |
`word.limit_left` |  10 | Limite do mapa esquerda | 
`word.limit_right` | 502 | Limite do mapa direita |

## Texos do Jogo ##
menssagens internacinalizadas no jogo em dois idiomas (Português/Inglês)

Constante | Português | Inglês | 
--------- | :----- | :-------- |
`pt` | Portugues | Ingles |	
`en` | Portuguese | English |
`press_start` | precione enter para jogar | press enter to start |
`menu_start` | Continuar/Novo Jogo | Continue/New Game |
`menu_lang` | Idioma: | Language: |
`menu_video` | Graficos | Graphics |
`menu_audio` | Audio | Sound |
`warn_title` | A V I S O | W A R N I N G
`warn_text` | Este jogo contem conteudo sensivel que algumas pessoas podem achar ofensivo ou perturbador. A producao nao e uma proposta de incentivo ao suicidio, mas uma oportunidade de valorizar a vida. Se precisar de ajuda, procure por atendimento ligando para o Centro de Valorizacao da Vida no Brasil no numero +55 188, ou utilize a linha internacional para Valorizacao da Vida +1 514 333 8823. | This game contains sensitive content which some people may find offensive or disturbing. The production is not a proposal for encourage suicide, but an opportunity to value life. If you need help call to the Brazilian Hot Line of Life Valorize Center at +55 188, or International Hot Line at NUMBER +1 514 333 8823. | 
`back` | Voltar | Return |
`video_palete` | Paleta | Pallete: |
`video_ratio` | Janela: | Ratio: |
`video_size` | Resolucao: | Resolution: |
`video_digto` | Digitacao: | Text Speed: |
`video_fnthd` | Letras em HD: | HD Fonts: |
`video_color` | Colorizar: | Colorize: |
`video_full` | Tela Cheia: | FullScreen: |
`beta` | ATENCAO: este jogo e uma demo muito inicial,\n o jogo nao esta concluido porque o programador bebeu demais.\n obrigado! | WARNING: This game is a low demo,\nthe game is not finished because the programmer drank too much.\n THKX! |
`menu_exit` | Sair | Exit |
`scorebord` | Placar dos Lideres | ScoreLeaders |
`interact_on` | ligar | turn on |
`interact_off` | desligar | turn off |
`interact_gap` | pegar | grab |
`menu_config` | Configuracoes | Options |
`game_name` | Simulador de Tedio | Tedious Simulator |
`video_lighthd` | Luzes em HD: | HD Lights: |
`psy_light` | luzes | light |
`psy_bed` | cama | bed |
`psy_tv` | televisao | television |
`psy_freezer` | geladeira | refrigerator |
`psy_sofa` | sofa | sofa |
`psy_radio` | radio | radio |
`psy_furnace` | fogao | stove |
`psy_microwave` | microondas | microwave |
`psy_chair` | cadeira | chair |
`psy_latern` | laterna | flashlight |
`psy_ruindows` | janela | window |
`psy_instagram` | privada | toilet |
`psy_power` | tomada | outlet |
`psy_switch` | interruptor | switch |
`interact_suicide_power` | Enfiar o garfo na tomada | sticks a fork in the outle |
`video_camspeed` | Velocidade Camera: | Cam Speed: |
`menu_audio_geral` | Volume Geral: | Volume General: |
`menu_audio_music` | Volume Musica: | Volume Music: |
`menu_audio_sfx` | Volume SFX: | Volume SFX: |
`interact_music_sandstorm` | ouvir musica sandstorm | play sandstorm music |
`interact_sleep_down` | dormir em | sleep in the |
`interact_open` | abrir | open |
`interact_close` | fechar | close |
`interact_videogame` | jogar videogame | play a game |
`interact_music_despacitos` | ouvir musica despacitos | play despacitos music |
`interact_sit_down` | sentar | sit on the |
`interact_sit_up` | levantar-se | get up |
`interact_shit_down` | cagar no vaso | pooping in the toilet |
`interact_shit_up` | se limpar | clean yourself |
`interact_urine_down` | mijar no vaso | piss in toilet |
`interact_urine_up` | fechar ziper | close zipper |
`interact_clog_papper` | entupir privada com papel higienico | clog toilet |
`interact_cooler_glasses` | colocar oculos escuros | put sunglasses |
`interact_music_turn_it` | escutar musica turn down for what | play turn down for what music |
`interact_drink_water` | beber agua | drink water |
`interact_furnace_gas` | ligar gas | turn on gas |
`interact_furnace_fire` | acender fogao | turn on stove |
`interact_furnace_off` | apagar fogao | turn off stove |