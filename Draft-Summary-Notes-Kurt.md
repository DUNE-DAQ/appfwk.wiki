work in progress...

28-Apr-2020, KAB: these are just some notes to help me keep track of various topics.  They reflect my understanding and opinions.

High-priority discussions to be had:
1. Whether _Buffers_ are more queue-like or more socket-like.  
    * This will be discussed on 01-May, with follow-up discussions, if needed.

Issues that describe code changes that can probably be implemented first and discussed by the group second:
1. 

Other topics:
1. Asynchronous command handling
    * This is the topic of [app-framework-base Issue #11](https://github.com/DUNE-DAQ/app-framework-base/issues/11) and [app-framework Pull Request #10](https://github.com/DUNE-DAQ/app-framework/pull/10)
    * Asynchronous handling of commands isn't needed for either of the two sample demonstrations (here and here) that I have in mind, so I wonder why this is a topic that needs to be addressed now.

Sample(s) that I would like to see or create:
1. Receiving a Start and a Stop command.  This would be useful for sample demo XYZ.
1. In a DAQProcess with more than one UserModule, specifying the order that each of the UserModules should receive a command of type X and a command of type Y.  This would be useful for sample demo XYZ.
