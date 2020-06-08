This page should contain the documentation for Queue interface. 

# Queue Interfaces and related objects

The overall diagram of the object used to move data between the DAQModules is 

![Queue UML](https://user-images.githubusercontent.com/31312964/84046595-38258300-a9a2-11ea-8743-56862a5d1020.png)

## `Queue` overview

This is the basic interface for all transport methods. 
Queue interfaces are quite simple: 
* they have a name used as a unique-ID inside a process to make all the connections
* they can `pop` and `push` objects
* they can check whether the previous methods can be performed based on the internal memory conditions of the queue. 

While the memory type transported by a queue is decided by the DAQModules, queue's types are strongly controlled by the framework. 
Users are not suppose to extend the queue and the available queues are defined in the framework with a dedicated `enum`. 

## `QueueRegistry`

This is the queue factory responsible to deliver to each DAQModule the queue based on the appropriate name. 
The service instantiates the queues based on their type and on the memory type to be exchanged between modules.
The queue's type is a configurable parameter and has to be one of those provided by the framework, the memory is specified by the module with a template request. 
In case two modules are connected by a queue with the same name but different type/memory  an ERS Issues is thrown. 

# Buffer Interface usage notes

* `DAQProcess` owns the Buffer instances via a map of name/`BufferI` shared pointers.
* UserModules should take behavior interface shared pointers for their needed Buffers in their constructor and store them as members for as long as they are needed.

