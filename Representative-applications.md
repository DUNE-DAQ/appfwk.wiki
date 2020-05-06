This page is the starting point of the specifications of each applications. Each dedicated application will have it's own wiki page where possible configurations are discussed and the details of each modules and buffers are described, e.g. inputs, outputs, possible policies for data transfer, etc.

Here is the list of the applications. 
* [Simple Readout application](https://github.com/DUNE-DAQ/app-framework-base/wiki/Simple-readout-application)
* Event Builder 
* [Simple list-reversal app](https://github.com/DUNE-DAQ/app-framework-base/wiki/Simple-list-reversal-application)
* [Small HLF Dispatcher demo](https://github.com/DUNE-DAQ/app-framework-base/wiki/Small-HLF-dispatcher-demo)
* [[Trigger Candidate Generator in ProtoDUNE I]]

## Notes on the required information
Each application page should provide the following information
* a set of diagrams to describe the overall structure and decomposition of the application in User Modules and buffers
* a description of all the UserModules that are necessary. An important key information is whether the modules functions can be reused in other part of the code: identifying common behaviour is the key to design re-usable code. In order to understand the CPU consumption the description should contain an estimation of the number of threads used by each module. 
* A description of all the possible Buffers that can be necessary to build the structure of the applications. Particular behaviours should be discussed. It will be assumed that each Buffer will be thread safe. 
* These applications are not doing trivial things and more comments on the overall structure are more than welcome. 