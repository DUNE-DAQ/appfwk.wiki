This page should contain the documentation for UserModule interface. 


![user module](https://user-images.githubusercontent.com/31312964/80396977-685f0980-88ad-11ea-9b3e-7d1138315e55.png)

The UserModule interfaces is quite simple and it consists of just 2 methods. Here is an attempt to describe them to help the implementation.

* The **status** of the UserModule is used so that the DAQ Process can be informed of the internal status of the module. The internal states have nothing to do with the final state machine of the whole DAQ. UserModeulStates are defined at the level of the level of the interfaces so that the DAQ process will know how to react to different states. This is the only way for the DAQProcess (and hence the CCM) to know if everything is ok as the module operations are happening in other threads.