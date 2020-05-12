# Developer Console #


## Depuration Mode ##

set integer value of `mode_debug` in `obj_framework_render` object to use depuration mode in the game, use development console for this pressing <kbd>F1</kbd>

boolean | integer | mode
------- | ------- | :---
`0b00001` | `1` | mob collision |
`0b00010` | `2` | player skeleton | 
`0b00100` | `4` | player looking |
`0b01000` | `8` | mob state |
`0b10000` | `16` | mouse hover collision |