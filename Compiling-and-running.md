Keeping in mind that these is a fast developing system, here some minimal instructions to compile and run the code.

## If you have access to cvmfs ups product areas

If you have access to the ups product areas `/cvmfs/dune.opensciencegrid.org/products/dune` and `/cvmfs/dune.opensciencegrid.org/dunedaq/products`, you can get set up simply by doing the following once you're in an empty directory:
```
curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh
chmod +x quick-start.sh
quick-start.sh
```
which will install the needed repos and provide you with a file you can then source to perform the build, `source_me_to_build`.

If you don't have access to the cvmfs product areas, then you can follow the instructions below. 

## Get the software
From the GitHub page, download all the different repositories that are necessary. Put them in the same directory (let's call it `MyTopDir`) together with a `CMakeLists.txt`. An example of the file is:

```cmake
cmake_minimum_required(VERSION 3.12)

project(dune-app-framework)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(ers)
add_subdirectory(app-framework-base)
add_subdirectory(app-framework)
```

<details><summary>Some details</summary>

### Note 1:

As of April 10, 2020, the `develop` branches in the `app-framework-base` and `app-framework` repos have the latest approved code. (Prior to the merge of the Pull Request on the 10th, we needed to check out special branches to build the code associated with the initial pull request.)

### Note 2:

If using Boost from UPS, it may be necessary to have the following in your top-level `CMakeLists.txt` so that ERS builds correctly:
```
set(Boost_USE_STATIC_LIBS OFF)
set(Boost_NO_BOOST_CMAKE ON)
set(BUILD_SHARED_LIBS ON)
find_package(Boost 1.70.0 COMPONENTS regex REQUIRED)

if(EXISTS $ENV{BOOST_INC})
include_directories($ENV{BOOST_INC})
endif()
```

</details>

Please note that the DUNE version of ERS does not provide shared object libraries so the package has to be compiled together with the application framework. This means that the repository has to be in the same directory as the application framework repositories and your ``CMakeLists.txt`` file has to be instructed to compile also ERS.

Before going on with the compilation, make sure your environment has all the necessary requirements, please see the [complete list here](https://github.com/DUNE-DAQ/app-framework-base/wiki/Third-Party-Software).


## Compiling
Once the structure is set up, you can prepare your `Makefiles` using `cmake` and then compile with `make`.

## Running
The commands listed above will build all the apps from the app directories in each repository. Just run the one you need.  For example, from MyTopDir, you can run `app-framework/apps/simple_test_app`.

<details><summary>Some additional information</summary>

### TRACE Messages

To enable the sending of TRACE messages to a memory buffer, you can set one of several TRACE environmental variables _before_ running `app-framework/apps/simple_test_app`.  One example is to use a command like `export TRACE_NAME=TRACE`.  (For more details, please see the [TRACE package documentation](https://cdcvs.fnal.gov/redmine/projects/trace/wiki/Wiki). For example, the [Circular Memory Buffer](https://cdcvs.fnal.gov/redmine/projects/trace/wiki/Circular_Memory_Buffer) section in the TRACE Quick Start talks about the env vars that you can use to enable tracing.)

To view the TRACE messages in the memory buffer, you can use the following additional steps:

* [if not done already] `export SPACK_ROOT=<your spack root> ; source $SPACK_ROOT/setup-env.sh`
* [if not done already] `spack load trace`
* `trace_cntl show` or `trace_cntl show | trace_delta -ct 1` (The latter displays the timestamps in human-readable format.  Note that the messages are listed in reverse chronological order in both cases.)

</details>
