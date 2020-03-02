This page defines the current language being used to describe elements of the DAQ Application Framework.

* **DAQ System**: A set of DAQ Applications working in concert to perform the functions needed to effect data acquisition.
* **DAQ Application**: A single unit of the DAQ System. DAQ Applications perform a defined set of tasks based on their configured User Modules.
* **User Module**: A distinct set of code which performs a specific task. Implemented by users, will be loaded into a DAQ Application. Can load plugins. Connected to other User Modules within a DAQ Application via queues.
* **Plugin**: A piece of code provided by the toolkit, characterized by a specific interface, to perform a single task. Multiple plugins with different implementations can exist for a single interface. Users of plugins should be shielded from any implementation details.
* **Queue**: A class which transports data between User Modules within a DAQ Application. May provide a queue-like interface or random access.
* **Interface**: As in C++, a defined set of methods which must be implemented.