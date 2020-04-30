28-Apr-2020, KAB: these are some notes to help me keep track of various topics.  They reflect my understanding and opinions.

Question of philosophy: I wonder if sample-application-driven-development might be a way to help us decide what to focus on and decide what features should be part of a first release.  Like test-driven-development, this would mean writing the sample app(s) first and then creating the infrastructure that brings them to life.

30-Apr: To follow up on this, a model that is becoming clearer in my mind from discussions with various people is to follow an iterative approach to the development of the Application Framework.  That is, finish up the work that is currently underway to produce some basic functionality, and then spend a little time (as a group and possibly in collaboration with a few colleagues from working groups) creating sample applications as a way to see how far we get, see what works well, and understand what topics should be addressed next.

<details><summary>few notes on AppFwk prototype 1</summary>

* reach consensus on the 'Buffer' interface and convert that to code
* provide one simple concrete 'Buffer' implementation
* provide a bare-bones unit test app for the one 'Buffer' implementation (primarily to demonstrate how unit tests should be structured)
* reach consensus on the UserModule prototype implementation
* consider the command-line command handling that we have already good enough for now
* logging - TBD, what to include
* config - hard-coded or nlohmann::json container or other simple container
* plugin loader - defer
* support for ordering the delivery of commands to UserModules - TBD, whether to defer or not
* sample UserModule that starts doing something when it receives a Start command and stops doing it when it gets a Stop command

</details>

***

High-priority discussions to be had:
1. Whether _Buffers_ are more queue-like or more socket-like.  
    * This will be discussed on 01-May, with follow-up discussions, if needed.

***

Issues that describe code changes that can probably be implemented first and discussed by the group second:
1. [app-framework-base Issue #14](https://github.com/DUNE-DAQ/app-framework-base/issues/14) : Buffer->Queue renaming
1. [app-framework-base Issue #12](https://github.com/DUNE-DAQ/app-framework-base/issues/12) : Buffer timeouts
1. [app-framework-base Issue #10](https://github.com/DUNE-DAQ/app-framework-base/issues/10) : constant reference args

***

Other topics:
1. Asynchronous command handling
    * This is the topic of [app-framework-base Issue #11](https://github.com/DUNE-DAQ/app-framework-base/issues/11) and [app-framework Pull Request #10](https://github.com/DUNE-DAQ/app-framework/pull/10)
    * This isn't needed for either of the two sample demonstrations that I have in mind at the moment ([SimpleListReversalApp](https://github.com/DUNE-DAQ/app-framework-base/wiki/Simple-list-reversal-application) and [SmallHLFDispatcherDemo](https://github.com/DUNE-DAQ/app-framework-base/wiki/Small-HLF-dispatcher-demo)), so I wonder if this topic can be deferred until later.
1. UserModule state flag
    * [app-framework-base Pull Request #13](https://github.com/DUNE-DAQ/app-framework-base/pull/13)
    * I'm not sure why this is needed now, but maybe we extend one of the sample applications to include a Status command that tickles the DAQProcess to print out the state of its UserModules?

*** 

Sample(s) that I would like to see or create:
1. Receiving a Start and a Stop command.  This would be useful for the [SimpleListReversalApp](https://github.com/DUNE-DAQ/app-framework-base/wiki/Simple-list-reversal-application).
1. In a DAQProcess with more than one UserModule, specifying the order that each of the UserModules should receive a command of type X and a command of type Y.  This would be useful for the [SimpleListReversalApp](https://github.com/DUNE-DAQ/app-framework-base/wiki/Simple-list-reversal-application).

***

Simplifications that I will gladly entertain:
* keep the existing command-line command infrastructure
* log messages to the console
* hard-code configuration parameters, or start using a simple container
    * I looked a bit at nlohmann::json.  
        * In terms of what we're familiar with, it looks like
            * ParameterSet::get<T>(key) would become json::at(key)
            * ParameterSet::get<T>(key, defaultValue) would become json::value(key, defaultValue)
            * the getter methods in nlohmann::json objects don't seem to have template parameters.  My guess is that this might be related to JSON values being less flexible in the type that they can be interpreted as (which is not necessarily a bad thing)
        * In one of my app-framework sandboxes, I modified simple_test_app.cc to demonstrate some simple use of nlohmann::json objects, and that was straightforward.

*** 

Thoughts on 'needs' from the Software Coordination group:
* recommendations and samples of deploying third-part software packages
* other...