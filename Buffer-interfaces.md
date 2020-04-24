This page should contain the documentation for Buffer interface. 

# Current Interfaces

## `BufferI`

This is the basic interface for all Buffer classes. Buffers are stored by `DAQProcess` as pointers to this interface in the `buffer_map`. This interface contains only the most basic methods needed by `DAQProcess`.

## `Buffer<T>`

This interface introduces template semantics for buffers. Any buffer implementations which can move multiple types of data should inherit from this interface or one of its descendants.

## `QueueSink<T>`, `QueueSource<T>`, (others: `SearchableSource<T>`, `RandomAccessSource<T>`, ...)

These are "behavior" interfaces, which define methods which are of interest to UserModules. UserModules should prefer behavior interfaces over specific implementations, as the `ModuleList` is responsible for instantiating implementations that satisfy the requirements of the UserModules on each end of the Buffer.

# Buffer Interface usage notes

* `DAQProcess` owns the Buffer instances via a map of name/`BufferI` shared pointers.
* UserModules should take behavior interface shared pointers for their needed Buffers in their constructor and store them as members for as long as they are needed.

