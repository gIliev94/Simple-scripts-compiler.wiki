In _**scripType**_ a command statement consists of _command keyword plus one or more parameters_ separated by _WHITESPACES_.

<br></br>
_Currently supported commands(with examples):_ 
* <h4>LINE</h4>
  
**Description:** _Draws a straight line.There are two line types supported - continuous( flag = 1 ) and dashed ( flag = 0 )_  
  
**Format:** _line [#color_hex_representation] [start_point_X] [start_point_Y] [end_point_X] [end_point_Y] [line_type]_  
  
**Example:** _line #00FF00 250 300 400 300 1_  
***
* <h4>POINT</h4>

**Description:** _Colors a pixel(effectively draws a point)._

**Format:** _point [#color_hex_representation] [point_X] [point_Y]_
  
**Example:** _point #FFFFFF 500 250_
***
- <h4>MOVE</h4>

Description: Moves the mouse cursor to a specified location.

Format: <i>move [point_X] [point_Y]</i>

Example: <i>move 1000 600</i>
***
- <h4>CLICK</h4>
  
Description: Performs a click of a mouse button. Only generic button clicks supported, i.e. - left, right, double click left. 
  
Format: <i>click [button]</i>
  
Example: <i>click leftdouble</i>
***
- <h4>PRESS</h4>
  
Description: Performs pressing of a special purpose button/combination(shortcut). Support is restricted to predefined use cases for now.
  
Format: <i>press [special_button] || [special_button + any_button]</i>
  
Example: <i>press ALT+F4</i>
***
- <h4>DELAY</h4>
  
Description: Delays next automation operation by given time in miliseconds. 
  
Format: <i>delay [delay_time_ms]</i>
  
Example: <i>delay 2000</i>
***
- <h4>TEXT</h4>
  
Description: Performs typing of text from the keyboard. Of course in some cases support is limited by the locally installed keyboard. 
  
Format: <i>text [text_plus_optional_special_symbols]</i>
  
Example: <i>text It`s something like this.</i>
***
- <h4>OPEN</h4>
  
Description: Opens up a program by executable(.exe) or opens up a website by address(leading with www prefix) in the default browser.
  
Format: <i>open [executable_with_extension_included] || [address_with_prefix_www]</i>
  
Example: <i>open notepad.exe</i>  

**[BACK TO "Getting Started"](https://github.com/gIliev94/Simple-scripts-compiler/wiki/Getting-started)**