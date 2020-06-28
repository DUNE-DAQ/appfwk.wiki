Keeping in mind that these is a fast developing system, here some minimal instructions to compile and run the code.

## If you have access to cvmfs ups product areas

If you have access to the ups product area `/cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products`, you can get set up simply by doing the following once you're in an empty directory (we'll refer to it as MyTopDir on this wiki):
```
curl -O https://raw.githubusercontent.com/DUNE-DAQ/daq-buildtools/develop/bin/quick-start.sh
chmod +x quick-start.sh
./quick-start.sh
```
which will install the needed repos and provide you with a file you can then source to set up the build environment, `setup_build_environment`, and an executable script you can run for builds, `build_daq_software.sh`. If, after running `quick-start.sh`, you want to build right away, all you need to do is the following:
```
. ./setup_build_environment  # Only needs to be done once in a given shell
./build_daq_software.sh
```
`build_daq_software.sh` will by default skip CMake's config+generate stages and go straight to the build stage _unless_ the `CMakeCache.txt` file isn't found in `./build` -- which is of course the case the first time you run it. If you want to remove all the contents of `./build` and run config+generate+build, all you need to do is add the `--clean` option, i.e.
```
./build_daq_software.sh --clean
```
And if, after the build, you want to run the unit tests, just add the `--unittest` option. Note that it can be used with or without `--clean`, so, e.g.:
```
./build_daq_software.sh --clean --unittest  # Blow away the contents of ./build, run config+generate+build, and then run the unit tests
```
You can also see these options if you run the script with the `--help` command, i.e.
```
./build_daq_software.sh --help
```
Finally, note that both the output of your builds and your unit tests are logged to files in the `./log` subdirectory. These files may have ASCII color codes which make them difficult to read with some tools; `more` or `cat`, however, will display the colors and not the codes themselves. 

You can, of course, also use CMake's native interface to run the config+generate, as well as the build stages. Keep in mind that if you do this (A) your output won't be logged for later troubleshooting, and (B) it's up to you to inform CMake how many of your system's processors you want to use (`build_daq_software.sh` will tell it to use all available processors).

If you don't have access to the cvmfs product area, then you can follow the instructions below. 

## Get the software
From the GitHub page, download all the different repositories that are necessary. Put them in the same directory (let's call it `MyTopDir`) together with a `CMakeLists.txt`. An example of the file is:

```cmake
cmake_minimum_required(VERSION 3.12)

project(dune-daq)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

add_subdirectory(ers)
add_subdirectory(appfwk)
```

<details><summary>Some details</summary>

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

## Note: Add the above lines before "add_subdirectory(ers)"
```

</details>

Please note that the DUNE version of ERS does not provide shared object libraries so the package has to be compiled together with the application framework. This means that the repository has to be in the same directory as the application framework repositories and your ``CMakeLists.txt`` file has to be instructed to compile also ERS.

Before going on with the compilation, make sure your environment has all the necessary requirements, please see the [[complete list here|Third-Party-Software]].


## Compiling
Once the structure is set up, you can prepare your `Makefiles` using `cmake` and then compile with `make`.

For example:
```
mkdir build
cd build
cmake ..
make -j8 # This parameter should be adjusted to reflect the number of CPU cores on your build machine
```
CMake only needs to be run manually once for a new build area, or if a file is added to a directory that is being parsed using a CMake file(GLOB ...) statement. Because of this, the CMakeLists.txt distributed with appfwk does not use file(GLOB...) and its use is discouraged for other DUNE-DAQ packages.

<details><summary>Using Ninja</summary>

The Ninja generator and build tool can be much faster than CMake with the Unix Makefiles generator (the default). Install Ninja or get the Ninja UPS product from SciSoft, then:

```
mkdir build_ninja
cd build_ninja
cmake -G Ninja .. # Should only have to be run once
ninja -j8 # Number of CPU cores
```

</details>

## Running
The commands listed above will build all the apps from the app directories in each repository. 
In order to run, the system needs to be instructed on where to look for the libraries that can be used to instantiate objects. 
In order to do that, the environmental variable `CET_PLUGIN_PATH` has to contain the path to your compiled `src` and `test` sub-directories. This is handled by the `./setup_runtime_environment` script which was placed in MyTopDir when you ran quick-start.sh; all you need to do is source it:
```
. ./setup_runtime_environment
```

Note that if you add a new repo to your development area you'll need to source the script again. 

Once the runtime environment is set, just run the application you need.  
For example, from MyTopDir, you can run 
```bash
build/appfwk/apps/daq_application -c QueryResponseCommandFacility -j appfwk/test/producer_consumer_dynamic_test.json
```

This example accepts commands _configure_, _start_, _stop_, _unconfigure_, _quit_.

<details><summary>daq_application Command Line Arguments</summary>

Use `daq_application --help` to see all of the possible options:
```
$ ./build/appfwk/apps/daq_application --help
./build/appfwk/apps/daq_application known arguments (additional arguments will be stored and passed on):
  -c [ --commandFacility ] arg CommandFacility plugin name
  -m [ --configManager ] arg   ConfigurationManager plugin name
  -s [ --service ] arg         Service plugin(s) to load
  -j [ --configJson ] arg      JSON Application configuration file name
  -h [ --help ]                produce help message
```

</details>

<details><summary>Some additional information</summary>



### TRACE Messages

To enable the sending of TRACE messages to a memory buffer, you can set one of several TRACE environmental variables _before_ running `appfwk/apps/simple_test_app`.  One example is to use a command like `export TRACE_NAME=TRACE`.  (For more details, please see the [TRACE package documentation](https://cdcvs.fnal.gov/redmine/projects/trace/wiki/Wiki). For example, the [Circular Memory Buffer](https://cdcvs.fnal.gov/redmine/projects/trace/wiki/Circular_Memory_Buffer) section in the TRACE Quick Start talks about the env vars that you can use to enable tracing.)

To view the TRACE messages in the memory buffer, you can use the following additional steps:

* [if not done already] `export SPACK_ROOT=<your spack root> ; source $SPACK_ROOT/setup-env.sh`
* [if not done already] `spack load trace`
* `trace_cntl show` or `trace_cntl show | trace_delta -ct 1` (The latter displays the timestamps in human-readable format.  Note that the messages are listed in reverse chronological order in both cases.)

</details>

## Next Steps

* [[Step-by-step instructions for creating your own DAQModule package|Step-by-step-instructions-for-creating-your-own-DAQModule-package]]
