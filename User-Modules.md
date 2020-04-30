This page should contain the documentation for UserModule interface. 


![user module](https://user-images.githubusercontent.com/31312964/80396977-685f0980-88ad-11ea-9b3e-7d1138315e55.png)

The UserModule interfaces is quite simple and it consists of just a few methods. Here is an attempt to describe them to help the implementation.

* The **status** of the UserModule is used so that the DAQ Process (and hence the CCM) can be informed of the internal threads statuses of the modules in a single applications. The internal states have nothing to do with the final state machine of the whole DAQ. `UserModeulStates` are defined at the level of the interfaces so that the DAQ process will know how to react to different states. Notice that is potentially the *only* way for the DAQProcess to know if everything is ok in the UserModule guts as the module operations are happening in other threads.

* execute_command is *the* way the commands are propagated from DAQProcess to the modules. Following CCM command definitions, each developers should implement the command identification and the proper response to each of them according to the functionalities of the Module. The function is supposed to return some information that can be sent back to CCM by the DAQProcess.

* Constructors are not specified in the diagram but they are playing an important role. The pointers to the buffer(s) necessary for the module are passed via the constructor. 

### Returning a future for a transition request
The system is a multi-thread infrastructure so transitioning between states in an asynchronous way is expected. Under these assumptions there two choices: the asynchronous command is handled by the module or by the DAQ Process. 
Returning a future is not an intuitive choice and it corresponds to let the UserModule developers to handle the asynchronicity. This choice came out of some observations/requests, which are summarised here, not in a specific order, numbers are added for easy referral. 
1. **Quick error reporting** - A transition can take quite some times, e.g. a configuration, and we want to report errors as soon as possible, not waiting until all the elements that are processing a command simultaneously are done. Returning a future allows to define two different moments that can be used to check if an exception is thrown: the moment the UserModule returns the future and the moment the shared state of the future is released. 
2. **Non blocking call** - As a general rule `execute_command` is requested to be a non-blocking function. The future allows to know when the transition is complete.
3. **Deferred blocking call** - Particular transitions might require for some part of their operations to not be executed in parallel. Since the asynchronous procedure is handled by the Module, the module can decide to perform some operations before returning the future and hence going on with operations that can be parallelised. 

There is an important drawback to this approach that is worth mentioning. Allowing UserModules to spawn threads might create a condition where there are too many threads. 