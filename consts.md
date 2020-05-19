values fixed defined in the game

## game controls ##

### Select Language ###
Keypad | Description | 
----- | :-------- | 
<kbd>A</kbd> <kbd>←</kbd> | Select portuguese | 
<kbd>D</kbd> <kbd>→</kbd> | Select english | 
<kbd>ENTER</kbd> | Confirm |

### Intro ###
Keypad | Description | 
----- | :-------- | 
<kbd>ESC</kbd> <kbd>ENTER</kbd> | Skip |

### Main Menu ### 
Keypad | Description | 
----- | :-------- | 
<kbd>ESC</kbd> | Previous state | 
<kbd>W</kbd> <kbd>↑</kbd> | Select up | 
<kbd>S</kbd> <kbd>↓</kbd> | Select down | 
<kbd>A</kbd> <kbd>←</kbd> | Previous | 
<kbd>ENTER</kbd> <br/> <kbd>D</kbd> <kbd>→</kbd> | Next | 

### Videogame Menu ### 
Keypad | Description | 
----- | :-------- | 
<kbd>ESC</kbd> | Previous state | 
<kbd>W</kbd> <kbd>↑</kbd> | Select up | 
<kbd>S</kbd> <kbd>↓</kbd> | Select down | 
<kbd>A</kbd> <kbd>←</kbd> | Select right | 
<kbd>D</kbd> <kbd>→</kbd> | Select left | 
<kbd>ENTER</kbd> | Next | 

### Gameplay ###
Keypad | Description | 
----- | :-------- | 
<kbd>ESC</kbd> | Select main menu | 
<kbd>W</kbd> <kbd>↑</kbd> | Look up | 
<kbd>S</kbd> <kbd>↓</kbd> | Look down | 
<kbd>A</kbd> <kbd>←</kbd> | Move left | 
<kbd>D</kbd> <kbd>→</kbd> | Move right |  
<kbd>SHIFT</kbd> | Move run | 
<kbd>Q</kbd> <kbd>E</kbd> | Switch interact | 
<kbd>ENTER</kbd> <br/> <kbd>F</kbd> | Interact |

### Game Over ###
Keypad | Description | 
----- | :-------- | 
<kbd>ENTER</kbd> | Skip to credits |

### Credits ###
Keypad | Description | 
----- | :-------- | 
<kbd>ESC</kbd> | Select main menu |
<kbd>ENTER</kbd> | Quickly |

## Object User Events|Alarms ##
Macro | Value | Description | 
--------- | ----- | :-------- |
`ev_init` | `0` | game change state | 
`ev_interact_use` | `1` | interact use |
`ev_interact_down` | `2` | interact secondary use |
`ev_interact_switch` | `3` | change interact |
`ev_interact_message` | `4` | text interact |
`ev_interact_broken` | `5` | when break mob |
`ev_litestep` | `6` | light step callback |
`ev_interact_using` | `7` | when using mob |
`ev_interact_enter` | `8` | approached the mob |
`ev_interact_exit` | `9` | away the mob |
`ev_mygame_restart_pos` | `10` | before game restart |
`ev_mygame_start_pos` | `11` | before game start |
<br> | `12` | |
<br> | `13` | |
`ev_mygame_restart` | `14` | game restart |
`ev_mygame_start` | `15` | game start |
