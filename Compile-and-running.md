Keeping in mind that these is a fast developing system, here some minimal instructions to compile and run the code.

## Get the software
From the GitHub page, download all the different repositories that are necessary. Put the in the same directory with a `CMakeList.txt`. An example of the file is:

```cmake
cmake_minimum_required(VERSION 3.12)

project(dune-app-framework)

set(CMAKE_CXX_STANDARD 17)

add_subdirectory(app-framework-base)
add_subdirectory(app-framework)
```

## Compiling

## Running