1. [Prerequisites For All Platforms](#prerequisites)
1. [Build for Linux](#build-for-linux)
   1. [Simple build](#linux-simple-build)
   1. [CMake arguments](#linux-cmake-arguments)
   1. [Explore output](#linux-explore)
1. [Build for Mac OS X](#build-for-mac)
   1. [Simple build](#mac-simple-build)
   1. [CMake arguments](#mac-cmake-arguments)
   1. [Explore output](#mac-explore)
1. [Build for Windows](#build-for-windows)
   1. [Simple build](#win-simple-build)
   1. [Explore output](#win-explore)

<a name="prerequisites"></a>
## Prerequisites for all platforms (Windows, Linux, Mac OS X)

1. [Qt 5](http://qt-project.org) &mdash; cross-platform application and UI framework. We recommend Qt 5.2 and above.
1. [CMake](http://www.cmake.org/) &mdash; cross-platform build system
1. [Boost](http://www.boost.org/) &mdash; cross-platform library

Check that `qmake`, `cmake` and `scons` are in your `PATH` variable. 

```bash
$ qmake --version
QMake version 3.0
Using Qt version 5.2.1
        
$ cmake --version
cmake version 2.8.10.1

<a name="build-for-linux"></a>
## Build for Linux

Before building Fastoredis, install `libssl-dev` package on your system.

<a name="linux-simple-build"></a>
#### Simple build

To build Fastoredis, run the following commands:
```sh
$ mkdir target
$ cd target
$ cmake ..
$ make
$ make install
```

We are assuming, that `target` folder is inside Fastoredis project's root:

```
/fastoredis
  /build
  /docs
  ...
  /target     <--  This folder is ignored in .gitignore
  ...
```

But you can specify absolute path to your /fastoredis folder:

    $ cmake /home/mike/projects/fastoredis

<a name="linux-cmake-arguments"></a>
#### CMake arguments:

<table>
  <tr>
    <th>Argument</th>
    <th>Description</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td><code>-DCMAKE_BUILD_TYPE</code></td>
    <td>Build type: <code>Release</code> or <code>Debug</code></td>
    <td><code>Debug</code></td>
  </tr>
  <tr>
    <td><code>-DOS_ARC</code></td>
    <td>Architecture: <code>32</code> for i386, and <code>64</code> for x86_64 (AMD64). </td>
    <td>Current CPU architecture will be used.</td>
  </tr>
  <tr>
    <td><code>-DCMAKE_INSTALL_PREFIX</code></td>
    <td>Install location</td>
    <td><code>CMAKE_OUT/install</code></td>
  </tr>
</table>

The following command will build 64-bit Fastoredis in release mode:

```
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DOS_ARC=64
```

<a name="linux-explore"></a>
#### Explore output

In `target/install` you can find `fastoredis` executable.

<a name="build-for-mac"></a>
## Build for Mac OS X

<a name="mac-simple-build"></a>
#### Simple build

To build Fastoredis, run the following commands:
```sh
$ mkdir target
$ cd target
$ cmake ..
$ make
$ make install
```

**Note.** 

If using a brew installed QT (or not standard  library install) do this before the ``` cmake .. ```

```export CMAKE_PREFIX_PATH=/usr/local/Cellar/qt5/VERSION(5.3.1)/lib/cmake```


We are assuming, that `target` folder is inside Fastoredis project's root:

```
/fastoredis
  /build
  /docs
  ...
  /target     <--  This folder is ignored in .gitignore
  ...
```

But you can specify absolute path to your /fastoredis folder:

    $ cmake /home/mike/projects/fastoredis

<a name="mac-cmake-arguments"></a>
#### CMake arguments:

<table>
  <tr>
    <th>Argument</th>
    <th>Description</th>
    <th>Default value</th>
  </tr>
  <tr>
    <td><code>-DCMAKE_BUILD_TYPE</code></td>
    <td>Build type: <code>Release</code> or <code>Debug</code></td>
    <td><code>Debug</code></td>
  </tr>
  <tr>
    <td><code>-DOS_ARC</code></td>
    <td>Architecture: <code>32</code> for i386, and <code>64</code> for x86_64 (AMD64). </td>
    <td>Current CPU architecture will be used.</td>
  </tr>
  <tr>
    <td><code>-DCMAKE_INSTALL_PREFIX</code></td>
    <td>Install location</td>
    <td><code>CMAKE_OUT/install</code></td>
  </tr>
</table>

The following command will build 64-bit Fastoredis in release mode:

```
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DOS_ARC=64
```

<a name="mac-explore"></a>
#### Explore output

In `target/install` you can find `Fastoredis` executable.

<a name="build-for-windows"></a>
## Build for Windows

<a name="win-simple-build"></a>
#### Prerequisites

1. Mingw: http://sourceforge.net/projects/mingwbuilds/
2. Build qt from sources: http://qt-project.org/wiki/Building_Qt_5_from_Git

#### Simple build

To build Fastoredis, run the following commands:
```sh
$ mkdir target
$ cd target
$ cmake ..
$ cmake --build . --target install --config Release
```

We are assuming, that `target` folder is inside Fastoredis project's root:

```
/fastoredis
  /build
  /docs
  ...
  /target     <--  This folder is ignored in .gitignore
  ...
```

But you can specify absolute path to your /fastoredis folder:

    $ cmake "d:\Projects\Fastoredis"

<a name="win-explore"></a>
#### Explore output

In `target/install` you can find `Fastoredis` executable.