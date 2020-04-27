This page should contain the documentation for UserModule interface. 


![user module](https://user-images.githubusercontent.com/31312964/80396977-685f0980-88ad-11ea-9b3e-7d1138315e55.png)

The UserModule interfaces is quite simple and it consists of just a few methods. Here is an attempt to describe them to help the implementation.

* The **status** of the UserModule is used so that the DAQ Process (and hence the CCM) can be informed of the internal threads statuses of the modules in a single applications. The internal states have nothing to do with the final state machine of the whole DAQ. *UserModeulState*s are defined at the level of the interfaces so that the DAQ process will know how to react to different states. Notice that is potentially the *only* way for the DAQProcess to know if everything is ok in the UserModule guts as the module operations are happening in other threads.

* execute_command is way the commands are propagated from DAQProcess to the modules. Following CCM definitions of commands, each developers should implement the command identification and the proper response to each of them according to the functionalities of the Module. The function is supposed to return some information that can be sent back to CCM by the DAQProcess.

## Returning a future for a transition request
