This page should contain the documentation for `DAQModule` interface. 

![DAQModule UML](https://user-images.githubusercontent.com/31312964/85146924-07690780-b246-11ea-9f6d-5605ccfbc652.png)

The `DAQModule` is the main insertion point for user-written code. 
Each `DAQModule` should be self-contained and focused on a single task. 
"Self-contained" means that it should not rely on the presence of any other DAQModules in the same application.
The "Single task" can be as complex as necessary to achieve desired functionality. 

The `DAQModule` interfaces has the role of associating each command to an operation. 
The association is dynamic and configurable but eventually to each command has to be associated a single function in that
* returns a void
* accept as an input a `const vector<string> &` from which to extract specific of the command.

## `GraphConstructor`
The `GraphConstructor` is the object that essentially decouples the configuration interfaces with the construction of the `DAQProcess`. 
In this context is relevant as it is the objects that defines the order followed by the `DAQProcess` to distribute the commands to the `DAQModules`. 

## Ownership and instantiation
Each DAQModule is instantiated by the `DAQProcess` and they are owd by it for all the lifetime of the application. 
The *appframework* does not limit the DAQModules that can be instantiated as it is expected that every package depending on the framework will add their own modules. 


