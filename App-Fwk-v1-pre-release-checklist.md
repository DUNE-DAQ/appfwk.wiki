# The list of action items to complete before releasing v1:

* [Kurt] create an example 'user' package that has a small number of example DAQModules and the JSON configuration file that should be used to create a DAQ application that uses them.  

* [Marco/Eric] Review wiki pages - delete obsolete pages and check that others are up-to-date

* Finish Folly Queue implementation integration

* Consistently replace trace and std::exception with ers

* [Alessandro] Change execute_command to a register command with callback interface ?

* [Phil/Pengfei] Include UPS-ified folly dependencies in cvmfs. Move/copy Phil's repo to generate the dependencies under DUNE DAQ.

* document the list of items that we knowingly deferred in v1.  This list is a candidate for a Wiki page and a README file in the appfwk repo.
  * Candidate topics:
    * the Queue pop() interface

* depending on the outcome of Alessandro's investigation into registering commands from DAQModules, possibly remove echo_test_app and DebugLoggingDAQModule from the appfwk repo.

* items from our 17-June discussion that are not covered elsewhere in this list:
  * benchmark the performance of the queues that we have in v1 (and document that performance in the release notes?)
  * Merge the latest single-CMakeLists.txt changes into the "develop" branch
  * [DONE] remove test/producer_consumer_test_app.cxx from the appfwk repo
  * add the setting of the cet_plugin_path env var to the source_me_to_build script
