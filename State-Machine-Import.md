# State Machine Import from UML Diagram
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-00.png)<br><br>
**U-Fabrik** allow to import **State Machine** from **UML Case tools**. 
In order to perform a import follow the next steps (see figure 1):
1. Select the XMI file where the State Machine is defined (Open File).
2. Create a State Machine Definition (Create).
3. Select the State Machine to import form the list (State Machine List).
4. Complete State Machine options.
5. Complete Transition options.
6. Complete State options.
7. Click Import.

**Figure 1**<br>
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-03.png)
<br>**Figure 2**<br>
Each element in the State Machine must be represented by a Class in the class diagram. The State Machine itself also must be represented by a Class.
This class structure must comply some requirements:
* All classes must have an attribute to describe its name.[in this case is name]
* State Machine class has a collection of Transitions (1 to N relation). [in this case is StateMachineDefinition]
* Transition class belong to one State Machine. [in this case is TransitionDefinition]
* Transition class has two 1 to 1 relations with State class. [in this case current and next - but these names can be overriden with start and end for example (start is current and end is next)]
* State class must have two boolean attributes (isInitial and isFinal). [in this case is StateDefinition]
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-01.png)
<br>**Figure 3**<br>
This figure show how the Import dialog elements are related to class diagram elements.
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-02.png)
<br>**Figure 4**<br>
In **Transition options** if "Start State Message" or "End State Message" have different name in the class diagram (in this case current and next) then those messages must implemented by simple answering the corresponding attribute:<br>
**TransitionDefinition**<br>
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-04.png)

# How the State Machine is Imported
The State Machine is imported as instances of the selected classes.
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-05.png)
A group of convenience methods are created within **"state machine"** category to handle **State Machine** **_states_** and **_transitions_**. This includes methods to the class that host the **State Machine** (in this case ForeignTransaction).
![](https://raw.githubusercontent.com/brunobuzzi/U-Fabrik/master/wiki/state-machine-06.png)