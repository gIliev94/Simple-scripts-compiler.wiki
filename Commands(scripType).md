In _**scripType**_ a command statement consists of _command keyword plus one or more parameters_ separated by _WHITESPACES_.

<br></br>  
_Available commands(with examples):_  
<br></br>
### ![line](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) LINE
  
**Description:** _Draws a straight line. Line types - continuous( flag = 1 ) and dashed ( flag = 0 )_  
  
**Format:** _line [#_followed_by_hex_color] [start_point_X] [start_point_Y] [end_point_X] [end_point_Y] [line_type]_  
  
**Example:** _line #00FF00 250 300 400 300 1_  
***
### ![point](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) POINT

**Description:** _Colors a pixel(effectively draws a point)._

**Format:** _point [#_followed_by_hex_color] [point_X] [point_Y]_
  
**Example:** _point #FFFFFF 500 250_
***
### ![move](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) MOVE

**Description:** _Moves the mouse cursor to a specified location._

**Format:** _move [point_X] [point_Y]_

**Example:** _move 1000 600_
***
### ![click](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) CLICK
  
**Description:** _Performs a click of a mouse button. Only generic buttons supported, i.e. - left, right._
  
**Format:** _click [left] || [right] || [leftdouble]_
  
**Example:** _click leftdouble_
***
### ![press](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) PRESS
  
**Description:** _Performs pressing of a special purpose button / combination(shortcut). A limited set is currently  available._
  
**Format:** _press [special_purpose_button] || [special_purpose_button + another_button]_
  
**Example:** _press ALT+F4_
***
### ![delay](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) DELAY
  
**Description:** _Delays next automation operation by given time in miliseconds._ 
  
**Format:** _delay [delay_time_ms]_
  
**Example:** _delay 2000_
***
### ![text](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) TEXT
  
**Description:** _Performs typing of text from the keyboard. Could be limited by a local keyboard._ 
  
**Format:** _text [text_to_type]_
  
**Example:** _text It`s something like this._
***
### ![open](https://github.com/gIliev94/Simple-scripts-compiler/blob/master/SimpleScript/wiki/commandTestIcon.png) OPEN
  
**Description:** _Starts a program as a new process / opens a page(in default browser) by URL (needs `www` prefix)._
  
**Format:** _open [file_name_with_extension] || [www_followed_by_URL]_
  
**Example:** _open notepad.exe_   
<br></br>  
**[BACK TO "Getting Started"](https://github.com/gIliev94/Simple-scripts-compiler/wiki/Getting-started)**