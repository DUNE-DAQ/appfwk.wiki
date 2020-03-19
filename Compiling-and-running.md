Keeping in mind that these is a fast developing system, here some minimal instructions to compile and run the code.

## Get the software
From the GitHub page, download all the different repositories that are necessary. Put them in the same directory (let's call it `MyTopDir`) together with a `CMakeLists.txt`. An example of the file is:

```cmake
cmake_minimum_required(VERSION 3.12)

project(dune-app-framework)

set(CMAKE_CXX_STANDARD 17)

add_subdirectory(app-framework-base)
add_subdirectory(app-framework)
```

## Compiling
Once the structure is set up, you can prepare your `Makefiles` using `cmake`

```bash
[MyTopDir]$ cmake .

[MyTopDir]$ make 
```

## Running
This will build all the app from the app directories in each repository. Just run the one you need.