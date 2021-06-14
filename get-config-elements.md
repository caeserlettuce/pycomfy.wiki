# how to get config elements
get config element by using:

`ELEMENT_1 = comfy.getElement(CONFIG_OBJECT, CONFIG_LINE, ELEMENT_NAME)`

`ELEMENT_1` again can be literally any name.

`CONFIG_OBJECT` is the where you opened the config to.

`CONFIG_LINE` is what line in the config the element is (starting at 0)

`ELEMENT_NAME` is the name of the element (the text before the equal sign)


Example:

`INPUT_NAME = comfy.getElement(CONFIG, 0, 'name')`

