## Setting up a development area

To create a new package, you'll want to install a DUNE-DAQ development environment and then create a new CMake project for the package. How to install and build the DUNE-DAQ development environment is described [here](https://github.com/DUNE-DAQ/appfwk/wiki/Compiling-and-running).

After installation, you'll see that there are already two CMake projects installed, appfwk and ers (daq-buildtools, which provides CMake modules for DUNE DAQ developers, is not itself a CMake project). You'll also notice that `ers` and `appfwk` are git repos; you'll want your project to reside in a git repo as well. 

## The superproject CMakeLists.txt

Every project which is installed in your development area is actually a subproject of the `dune-app-framework` CMake superproject. The superproject's `CMakeLists.txt` file is constructed when you run `quick-start.sh`, and resides in the directory out of which you ran it. The CMake code in that file globally influences the CMake code of each project which is a subdirectory; this influence includes:

* Ensuring that all code is compiled under extension-free, standard C++17
* Ensuring that a full set of standard compiler warnings are used
* Ensuring that the DUNE C++ code linters can work with your C++ code
* Ensuring that the CMake functions defined in `daq-buildtools/CMake/DAQ.cmake` are available to your CMake code
* Ensuring that you won't need to write any CMake code in order for your C++ code to find headers associated with Boost, or the appfwk or ers projects
* Providing two CMake variables, `DAQ_LIBRARIES_UNIVERSAL` and `DAQ_LIBRARIES_UNIVERSAL_EXE`, which define dependencies that any typical DUNE DAQ library (`DAQ_LIBRARIES_UNIVERSAL`) or executable (`DAQ_LIBRARIES_UNIVERSAL_EXE`) should link in

You'll also notice that the ers and appfwk projects are added in `CMakeLists.txt` via the passing of their subdirectories to CMake's `add_subdirectory` command; once you have your project subdirectory, you'll want to add it to the superproject `CMakeLists.txt` file as well so it knows your work should be part of the overall build. 

## source_me_to_build

As you've discovered from the Compiling-and-Running section you were pointed to earlier, `quick-start.sh`, along with constructing the superproject `CMakeLists.txt` file, also constructs a file called `source_me_to_build` which does what it says it's going to do. The first time it's sourced in an environment (but not subsequent times), prior to building it also performs ups setups of dependencies (Boost, etc.) which `ers` and `appfwk` rely on. If you have any new dependencies, you'll want to add them by looking for the `setup_returns` variable in `source_me_to_build` and extending it, e.g.

```
setup dependency_I_am_introducing version_of_the_dependency # And perhaps qualifiers, e.g., -q e19:debug
setup_returns=$setup_returns"$? "
```

The `source_me_to_build` script uses `setup_returns` to check that all the packages were setup without a nonzero return value. 

If you're in the directory in which you ran `quick-start.sh`, you can look at `ers/CMakeLists.txt` and `appfwk/CMakeLists.txt` for examples of project CMakeLists.txt files. 

You may also want to set up additional environment variables for your new project in `source_me_to_build`. An example of this can be found near the end of the file, with this line:
```
. $builddir/appfwk/scripts/setupForRunning.sh
```
...which sets path and lib variables needed by appfwk executables. 


