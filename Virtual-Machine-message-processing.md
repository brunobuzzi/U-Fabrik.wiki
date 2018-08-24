Each **UML Class** has a collection of implementations to perform some behavior. Each **Implementation** is a/an (Abstract Syntax) **Tree** of **Nodes**. Each time a source of a implementation is compiled a **Tree** of **Nodes** is created for the **Implementation**.<br><br>

When  **message** is sent to **anObject** then the **Virtual Machine**:<br>
1. Fetch the Implementation to execute.<br>
2. Apply/Execute the Implementation of the receiver object [**anObject**].<br>
 2.1. An Execution Snapshot is created as a Context and all nodes of the implementation are processed.<br>
 2.2. Some node (messages sent) with take this process to step 1) again.<br>

![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/vm-processing.png)