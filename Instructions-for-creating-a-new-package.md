_JCF, Jul-20-2020: the following manual is under construction and will be completed in a day or so_


## Setting up a development area

To create a new package, you'll want to install a DUNE-DAQ development environment and then create a new CMake project for the package. How to install and build the DUNE-DAQ development environment is described [[here|Compiling-and-running]].

By the time you've set up the development environment as described in the linked instructions, you'll have already downloaded, built, and locally installed the CMake project for appfwk. You'll likely also have noticed that `./appfwk` is a git repo; you'll want your project to reside in a git repo as well. 

## Your project's CMakeLists.txt file

Every DUNE DAQ package should have one and only one CMakeLists.txt file, in the base directory of the package. In a moment, we'll go over the `./appfwk/CMakeLists.txt` as an example of a project's CMakeLists.txt file. However, while a lot can be learned from looking at the CMakeLists.txt file and reading this documentation, realize that CMake is a full-blown programming language, and like any programming language, the more familiar you are with it the easier life will be. It's extensively documented online; in particular, if you want to learn more about specific CMake functions you can go [here](https://cmake.org/cmake/help/v3.17/manual/cmake-commands.7.html) for a reference guide of CMake commands, or, if you've sourced `setup_build_environment` (so CMake is set up), you can even learn at the command line via `cmake --help-command <name of command>`

However, on top of the CMake language itself, there are CMake functions which have been written specifically for DUNE DAQ development, and there's a structure your CMake code should follow. Let's look at the `appfwk/CMakeLists.txt` file. Because of CMake's documentation elsewhere we'll focus on the DUNE-specific functionality. Near the top of the file, you'll see the following:
```
set(CMAKE_MODULE_PATH ${CMAKE_CURRENT_SOURCE_DIR}/../daq-buildtools/cmake ${CMAKE_MODULE_PATH})
include(DAQ)
```
This is currently (Jul-20-2020) how we ensure that the CMakeLists.txt file has access to the standard DUNE DAQ CMakeLists.txt functions. It imports the DAQ module which is located in the daq-buildtools repo which is downloaded when you ran quick-start.sh. It's followed by a call to a macro from that module which sets up a standard DUNE CMake environment for your CMakeLists.txt file:
```
daq_setup_environment()
```
To get specific, daq_setup_environment() will do the following:
* Enforce the use of standard, extension-free C++17
* Ensure libraries are built as shared, rather than static
* Allow our linter scripts to work with the code 
* Tell the CMake `find_package` function to look in the local `./install` subdirectory of the development area for packages (e.g., appfwk)
* Have gcc use standard warnings
* Support the use of CTest for the unit tests

Further along in the CMakeLists.txt file, you'll see calls to a function called `point_build_to`. CMake commands which are specific to the code in a particular subdirectory tree of your project should be clustered in the same location of the the CMakeLists.txt file, and they should be prefaced with the name of the subdirectory wrapped in the `point_build_to` CMake function. E.g., for the code in `appfwk/apps` we have:
```
point_build_to( apps )

add_executable(daq_application apps/daq_application.cxx)
target_link_libraries(daq_application ${Boost_PROGRAM_OPTIONS_LIBRARY} appfwk)
```
Here, `point_build_to(apps)` will ensure that the ensuing targets will be placed in a subdirectory of the `${CMAKE_BINARY_DIR}` directory (build directory) whose path mirrors the path of the source itself. To get concrete, this command means that after a successful build we'll have an executable, `./build/appfwk/appfwk/apps/daq_application`, where that path is given relative to the base of your entire development area. Without this function call it would end up as `./build/appfwk/appfwk/daq_application`. Notice that the `./build/appfwk` is the root of the build area here; hence the double `appfwk`. 

Another function currently provided by the DAQ CMake module is `add_unit_test`. Examples of this function's use can be found at the bottom of the `appfwk/CMakeLists.txt` file, e.g.:
```
add_unit_test(DAQModule_test          appfwk )
```
If you pass this function a name, e.g., `MyComponent_test`, it will create a unit test executable off of a source file called `<your packagename>/unittest/MyComponent_test.cxx`, and handle linking in the Boost unit test dependencies. You can also optionally have in link in other libraries by providing them as arguments; in the above line of code, the `appfwk` library produced by the package itself needs to be linked in since it contains the implementation of DAQModule, which the generic add_unit_test function knows nothing about. 

At the bottom of CMakeLists.txt, you'll see the following function:
```
daq_install( VERSION 1.0.0
             TARGETS daq_application
                     appfwk
                     VectorIntFanOutDAQModule_duneDAQModule StringFanOutDAQModule_duneDAQModule NonCopyableTypeFanOutDAQModule_duneDAQModule
           )
```
The signature of this function is hopefully self-explanatory; basically when you call it it will install your code in the local `./install` directory, stamped with the version you provide it (format `X.Y.Z`, all integers) and the targets (executables, shared object libraries) you wish to make available to others who want to use your package. You'll also need to add a special file to your project for this function to work; this is discussed more fully in the "Installing your project as a local package" section later in this document. 

Now, some more general comments. When you write code in CMake good software development principles generally apply. Writing your own macros and functions you can live up to the [Don't Repeat Yourself principle](https://en.wikipedia.org/wiki/Don%27t_repeat_yourself); an example of this can be found in the definition of the `MakeDataTypeLibraries` macro, which helps avoid boilerplate while instantiating the FanOutDAQModule template class for various types and giving these instantiations well-motivated names. Note that this macro makes use of the `configure_file` command which lets you modify source files with CMake environment variables. 

Another thing to be aware of: since you're using a single CMakeLists.txt file, the scope of your decisions can extend to all ensuing code. So, e.g., if you add the line `link_libraries( bloated_library_with_extremely_common_symbol_names )` then all ensuing targets from `add_executable`, `add_library`, etc., will get that linked in. For this reason, prefer a target-specific call such as `target_link_libraries(executable_that_really_needs_this_library bloated_library_with_extremely_common_symbol_names)` instead. In modern CMake it's considered a best practice to avoid functions which globally link in libraries or include directories, and to make things target-specific instead. 

## setup_build_environment

As you've discovered from the Compiling-and-Running section you were pointed to at the start of this Wiki, `quick-start.sh` constructs a file called `setup_build_environment` which does what it says it's going to do. It performs ups setups of dependencies (Boost, etc.) which `appfwk` specifically, and in general most likely any package you'll write, rely on. If you have any new dependencies which are stored as ups products in the /cvmfs/dune.opensciencegrid.org/dunedaq/DUNE/products/ ups products area, you'll want to add them by looking for the `setup_returns` variable in `setup_build_environment`. You'll see there are several packages where for each package, there's a ups setup followed by an appending of the return value of the setup to `setup_returns`. You should do the same for each dependency you want to add, e.g.

```
setup <dependency_I_am_introducing> <version_of_the_dependency> # And perhaps qualifiers, e.g., -q e19:debug
setup_returns=$setup_returns"$? "
```

The `setup_build_environment` script uses `setup_returns` to check that all the packages were setup without a nonzero return value. 

You may also want to set up additional environment variables for your new project in `setup_build_environment`. 

## Installing your project as a local package

If you anticipate that your package (we'll call it MyPackage) will be something other packages depend on (as opposed to, e.g., just a set of executables), you'll need to adhere to the following procedure in order to have it installed. Once your package is installed, it means other packages can access the libraries, public headers, etc., provided by your package via CMake's `find_package` command, i.e.:
```
# If other users call this, they can use your code
find_package(MyPackage)
```

For starters, you'll want to call the DAQ module's `daq_install` function at the bottom of your CMakeLists.txt file. How to do so has already been described earlier in this document. 

You'll also want to make sure that projects which link in your code know where to find your headers. If you look in the appfwk's CMakeLists.txt file, you'll see the following:
```
target_include_directories(appfwk PUBLIC $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}/include> $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}> )
```
...and what this will do is tell targets in other projects where to find headers when they link in the appfwk library. The code uses [CMake generator expressions](https://cmake.org/cmake/help/latest/manual/cmake-generator-expressions.7.html) so that the target will know either to look in a subdirectory of your `./install` area or a local build directory depending on whether or not it's using an installed version of appfwk. ${CMAKE_INSTALL_INCLUDEDIR} is set in the GNUInstallDirs module, which is imported as a consequence of importing our DAQ module. The value of the variable defaults to "include" and it's unlikely you'd want to change it.  

A major thing you should be aware of is that when you call CMake's `find_package` function, it will look for a file with the name `MyPackageConfig.cmake` in a predetermined set of directories. The `daq_setup_environment` function discussed at the top of this page ensures that one of those directories is your local `./install/MyPackage` directory. What a standard `MyPackageConfig.cmake` file should look like with modern CMake is documented in many places on the web, but in order to make life as easy as possible there's a templatized version of this file in the daq-buildtools package. Assuming you've got a `./MyPackage` repo in your development area, you can do the following:
```
cd ./MyPackage
cp ../daq-buildtools/configs/Config.cmake.in .
```
and then let's look the contents of `Config.cmake.in`:
```

@PACKAGE_INIT@

include(CMakeFindDependencyMacro)

# Insert find_dependency() calls for your package's dependencies in                                                        
# the place of this comment. Make sure they match up with the                                                              
# find_package calls in your package's CMakeLists.txt file                                                                 

set_and_check(targets_file ${CMAKE_CURRENT_LIST_DIR}/@PROJECT_NAME@Targets.cmake)
include(${targets_file})

check_required_components(@PROJECT_NAME@)
```
The only part of this file you need to worry about is the comment. In place of this comment, you'll want to call CMake's `find_dependency` function (details [here](https://cmake.org/cmake/help/latest/module/CMakeFindDependencyMacro.html)) for each package that MyPackage depends on; this ensures that developers who call `find_package(MyPackage)` don't need to have explicit `find_package` calls on these dependencies.

Once you've edited this file as described, from the base of your development area you can then run 
```
./build_daq_software.sh --install --pkgname MyPackage
```
without receiving an error message informing you that installation isn't an option. 
