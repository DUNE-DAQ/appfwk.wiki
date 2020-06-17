This page contains a starting point to write a new DAQ Module compatible withe operation of the application framework. 

# Code
From the C++ point of view, DAQ modules are implementation of a [DAQ Module interface](https://github.com/DUNE-DAQ/appfwk/wiki/DAQModules). 
That means that apart from the constructor (that receives a name) only one module has to be implemented: `execute_command()`.  

The overload function has to be a non blocking set of operations that changes the internal status of the module according to the command received. 
It is expected that the operations of the DAQ Module are carried on in other threads under the control of the DAQModule itself. 
No restrictions on the number of threads is in place at the moment.

## Good practices
Every piece of code that is related to the application framework will be part of a large suite of software that will required long term maintenance and support given the long lifetime of the DUNE experiment.
It is important that the [style guide](https://github.com/DUNE-DAQ/styleguide) is respected.

<!--
 ## Thread Helper
Writing thread safe code can be disorienting. 
The application framework provides a utility called [ThreadHelper](https://github.com/DUNE-DAQ/appfwk/blob/develop/include/appfwk/DAQModuleThreadHelper.hpp) that can be used in order to facilitate the Module development.
-->

# Compilation
DAQMOdules need to be allocated dynamically simply via their name. 
In order to do that, each implementation (`cpp` file) needs to have a call to the macro `DEFINE_DUNE_DAQ_MODULE(<name_including_namespace>)` for example
```C++
DEFINE_DUNE_DAQ_MODULE(dunedaq::appfwk::DebugLoggingDAQModule)
```
In order to generate a shared object library that is linkable in runtime from the application framework, the name of the library has to be the in the form `<package>_<module_name_no_namespace>_duneDAQModule`.
This can be achieved simply adding a line in the `CMakeLists.txt` file of your project in the form `add_library(<package>_<module_name_no_namespace>_duneDAQModule  path/to/my/file.cpp)`. 
For example:
```CMake
add_library(appfwk_DebugLoggingDAQModule_duneDAQModule test/DebugLoggingDAQModule.cpp)
```