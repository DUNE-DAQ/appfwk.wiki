This page should contain the documentation for `DAQModule` interface. 

![DAQModule UML](https://user-images.githubusercontent.com/31312964/84055562-e9c9b180-a9ac-11ea-9c9d-26313373c6ab.png)

The `DAQModule` interfaces is quite simple and it consists of just a few methods. 
Here is an attempt to describe them to help the implementation.

* execute_command is *the* way the commands are propagated from DAQProcess to the modules. 
Following CCM command definitions, each developers should implement the command identification and the proper response to each of them according to the functionalities of the Module. 

## `GraphConstructor`

## Ownership 

