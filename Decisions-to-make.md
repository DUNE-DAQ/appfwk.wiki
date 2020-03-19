There are a number of _urgent_ items to be defined in order to advance in the design of the code. This page is supposed to be a reference for the choices we have to make.

## FSM 
What are the states we want/need? A starting point can be seen in the code attempted by Eric. [StateMachine.hh](https://github.com/DUNE-DAQ/app-framework-base/blob/eflumerf/InitialStructureForDAQProcess/include/app-framework-base/Core/StateMachine.hh)

### Transitions
* **Start** : 
* **Stop** :

### MachineStates
* **Initial**
* **Booted**
* **ModulesRegistered**
* **Configured**
* **Running**

## Configuration
Right now we are assuming a very simple configuration interface 
`std::list<std::string> args` which is probably not enough. We need to make a decision on how to handle reconfiguration. 