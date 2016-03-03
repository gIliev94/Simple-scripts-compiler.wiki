In _**scripType**_ a command statement consists of _command keyword plus one or more parameters_ separated by _WHITESPACES_.

<br></br>
_Currently supported commands(with examples):_
<br></br>
* <h4>LINE</h4>
  
**Description:** _Draws a straight line. Line types - continuous( flag = 1 ) and dashed ( flag = 0 )_  
  
**Format:** _line [# + color_hex] [start_point_X] [start_point_Y] [end_point_X] [end_point_Y] [line_type]_  
  
**Example:** _line #00FF00 250 300 400 300 1_  
***
* <h4>POINT</h4>

**Description:** _Colors a pixel(effectively draws a point)._

**Format:** _point [# + color_hex] [point_X] [point_Y]_
  
**Example:** _point #FFFFFF 500 250_
***
* <h4>MOVE</h4>

**Description:** _Moves the mouse cursor to a specified location._

**Format:** _move [point_X] [point_Y]_

**Example:** _move 1000 600_
***
* <h4>CLICK</h4>
  
**Description:** _Performs a click of a mouse button. Only generic button clicks supported, i.e. - left, right, double click left._
  
**Format:** _click [button]_
  
**Example:** _click leftdouble_
***
* <h4>PRESS</h4>
  
**Description:** _Performs pressing of a special purpose button/combination(shortcut). Support is restricted to predefined use cases for now._
  
**Format:** _press [special_button] || [special_button + any_button]_
  
**Example:** _press ALT+F4_
***
* <h4>DELAY</h4>
  
**Description:** _Delays next automation operation by given time in miliseconds._ 
  
**Format:** _delay [delay_time_ms]_
  
**Example:** _delay 2000_
***
* <h4>TEXT</h4>
  
**Description:** _Performs typing of text from the keyboard. Of course in some cases support is limited by the locally installed keyboard._ 
  
**Format:** _text [text_plus_optional_special_symbols]_
  
**Example:** _text It`s something like this._
***
* <h4>OPEN</h4>
  
**Description:** _Opens up a program by executable(.exe) or opens up a website by address(leading with www prefix) in the default browser._
  
**Format:** _open [executable_with_extension_included] || [address_with_prefix_www]_
  
**Example:** _open notepad.exe_  

**[BACK TO "Getting Started"](https://github.com/gIliev94/Simple-scripts-compiler/wiki/Getting-started)**