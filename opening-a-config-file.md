# how to open a config file
open a config file by using:

`CONFIG_OBJECT = comfy.openConfig("/path/to/config.txt")`

`CONFIG_OBJECT` can be literally any name, just as long as you can easily use it later.


Example: 

`CONFIG = comfy.openConfig("./config.txt")`

`comfy.openConfig` will output a list of each line in the config.