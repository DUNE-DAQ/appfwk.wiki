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

<details><summary>Some details</summary>

### Note 1:

As of April 10, 2020, the `develop` branches in the `app-framework-base` and `app-framework` repos have the latest approved code. (Prior to the merge of the Pull Request on the 10th, we needed to check out special branches to build the code associated with the initial pull request.)

</details>

## Setting up Spack repository

Dependencies for the app-framework packages are managed via Spack. The instructions below describe how to install Spack and relevant software packages. It is probably best to do the spack installation outside of MyTopDir.  That way, if you create multiple MyTopDir(s), the same spack installation can be used for all of them.  Also, there seems to be some modification to `$HOME/.spack/linux/compilers.yaml` when we run `spack compiler find`.  With a single spack installation, the modifications to this file don't keep multiplying.
[Another caveat: when these instructions were tried on an AFS disk on the lxplus cluster, the `spack bootstrap` failed because of a failed `chmod 02755` call.  We could look into this problem, or maybe we just avoid AFS.]

```bash
# Install Spack
git clone https://github.com/spack/spack.git
cd spack
echo "export SPACK_ROOT=$PWD;. \$SPACK_ROOT/share/spack/setup-env.sh" >setup-env.sh
source setup-env.sh
spack bootstrap

# OPTIONAL: Install FNAL Spack buildcache
spack mirror add  --scope site fnal https://spack-cache-1.fnal.gov/binaries/
spack buildcache keys --install --force
spack buildcache keys --trust

# Install spack_art repository for FNAL-developed products (TRACE & cetlib)
cd var/spack/repos
git clone https://cdcvs.fnal.gov/projects/spack-planning-spack_art spack_art
cd ../../../etc/spack
cp defaults/repos.yaml .
echo '  - $spack/var/spack/repos/spack_art' >>repos.yaml
cd ../..

# Install dependencies
spack install gcc@8.2.0
spack load gcc@8.2.0
spack compiler find
spack install boost@1.70.0 %gcc@8.2.0
spack install --no-checksum trace@3.15.08 %gcc@8.2.0
```

<details><summary>Some details</summary>

### Note 2:

Currently, the fermilab spack cache (https://spack-cache-1.fnal.gov/binaries/build_cache/index.html) doesn't have all of the packages that we want for the flavors that we want.  As these get populated, this cache will become more useful.

### Note 3:

If you lose your connection before completing the spack installation instructions above, you can simply `cd` to the spack installation directory, re-run `source setup-env.sh`, and then continue with the steps that you haven't done already.

### Note 4:

For reference, 

* the spack bootstrap installs zlib, tcl, and environment-modules
* the installation of gcc includes libsigsegv, pkgconf, zlib, m4, nurses, libtool, readline, gdbm, perl, autoconf, automake, gmp, mpfr, isl, and mpc
* the installation of boost includes libiconv, zlib, diffutils, and bzip2
* the installation of trace includes pkgconf, ncurses, readline, gdbm, perl, openssl, cmake, and cetmodules
* the installed products are placed into `$SPACK_ROOT/opt/spack/<arch>/<compiler>/<package>`

</details>

## Compiling
Once the structure is set up, you can prepare your `Makefiles` using `cmake`

```bash
[MyTopDir]$ export SPACK_ROOT=<your spack root here>
[MyTopDir]$ source $SPACK_ROOT/setup-env.sh
[MyTopDir]$ spack load gcc
[MyTopDir]$ spack load cmake
[MyTopDir]$ spack load boost
[MyTopDir]$ spack load trace

[MyTopDir]$ cmake .

[MyTopDir]$ make 
```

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
