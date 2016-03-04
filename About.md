**_SimpleScript_** is a compiler for predefined set of actions that one would like to run automatically - simple automation scripts. It employs the `java.awt.Robot`(see [documentation](http://docs.oracle.com/javase/1.5.0/docs/api/java/awt/Robot.html)) class for most of the supported functionality, but furthermore it also provides capabilities for basic 2D drawing, executing external programs(as new processes) and visiting web pages.   
       
For the purpose of simplicity the actual scripting happens through the use of a very simplistic facade - language, called **_scripType_**, designed specifically for this compiler.  

Originally ment to be an exercise environment for students. Although the compiler could certainly cover basic automation scenarios with relatively low effort required from the user, designing the script.

All executable statements within the script are called commands and conform to standarts for parameters and format defined for _**scripType**_ (see **[getting started](https://github.com/gIliev94/Simple-scripts-compiler/wiki/Getting-started)**).