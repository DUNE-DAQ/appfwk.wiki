# The list of action items to complete before releasing v1:

* [Kurt] create an example 'user' package that has a small number of example DAQModules and the JSON configuration file that should be used to create a DAQ application that uses them.  (am I supposed to be using the top-level CMakeLists.txt from John's issue34_improved_single_cmakelists branch as a starting point, or the top-level one from the develop branch?)
* [Marco/Eric] Review wiki pages - delete obsolete pages and check that others are up-to-date
* Finish Folly Queue implementation integration
* Consistently replace trace and std::exception with ers
* [Alessandro] Change execute_command to a register command with callback interface ?
* [Phil/Pengfei] Include UPS-ified folly dependencies in cvmfs. Move/copy Phil's repo to generate the dependencies under DUNE DAQ.

* document the list of items that we knowingly deferred in v1.  This list is a candidate for a Wiki page and a README file in the appfwk repo.
  * Candidate topics:
    * the Queue pop() interface

* depending on the outcome of Alessandro's investigation into registering commands from DAQModules, possibly remove echo_test_app and DebugLoggingDAQModule from the appfwk repo.

