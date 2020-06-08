This page should contain the documentation for Queue interface. 

# Queue Interfaces and related objects

The overall diagram of the object used to move data between the DAQModules is 

![Queue UML](https://user-images.githubusercontent.com/31312964/84046595-38258300-a9a2-11ea-8743-56862a5d1020.png)

## `Queue` overview. 

This is the basic interface for all transport methods. 
Queues objects are not directly accessible from the DAQModule side: DAQModules can simply construct DAQSink 
Buffers are stored by `DAQProcess` as pointers to this interface in the `buffer_map`. This interface contains only the most basic methods needed by `DAQProcess`.

## `Buffer<T>`

This interface introduces template semantics for buffers. Any buffer implementations which can move multiple types of data should inherit from this interface or one of its descendants.

## `QueueSink<T>`, `QueueSource<T>`

These are "behavior" interfaces, which define methods which are of interest to UserModules. UserModules should prefer behavior interfaces over specific implementations, as the `ModuleList` is responsible for instantiating implementations that satisfy the requirements of the UserModules on each end of the Buffer.

# Buffer Interface usage notes

* `DAQProcess` owns the Buffer instances via a map of name/`BufferI` shared pointers.
* UserModules should take behavior interface shared pointers for their needed Buffers in their constructor and store them as members for as long as they are needed.

