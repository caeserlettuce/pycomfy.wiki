# how to make a config file

make a config file by using:

`comfy.makeConfig("/path/to/config.txt", ['config_element_1', 'config_element_2'])`

the strings inside of the list are the elements the user will be giving values to. 


Example:

`comfy.makeConfig("./config.txt", ['name', 'date'])`