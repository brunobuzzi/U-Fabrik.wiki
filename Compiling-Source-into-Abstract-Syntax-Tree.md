In order to create an **Abstract Syntax Tree** from source code the **Smalltalk Parser** is used.<br>
When the **AST** is processed by the **UML Virtual Machine** for each **Message Node** in the tree (in red) an instance of **UMLExecutionSnapshot** is created.<br><br>
This snapshot contain all temp variables and other temporary objects of the execution. When the execution is finished the snapshot is deleted.<br><br>
All nodes of the **AST** are visited until the execution is finished.<br><br>
In order to do this the **UMLExecutionSnapshot** must know how to process each possible node in the **AST**.

![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/compilation-01.png)

