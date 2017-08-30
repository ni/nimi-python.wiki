# Introduction

This project consists of

* **A [Mako](http://www.makotemplates.org)-based code generator** that given Python metadata creates Python bindings for a NI Modular Instruments driver (i.e. NI-SCOPE).
* Per-driver metadata split into two parts:
    * One is code-generated and supplied by NI using internal tools. While this is submitted to GitHub, it is not meant to be manually edited by developers.
    * Second is "add-on" supplementary metadata that is specific to the Python bindings. This is manually created and edited by developers.

# Goals

* Use both unit tests and system tests to provide comprehensive coverage
* Minimize the barrier of entry for running tests
    * Unit tests:
        * Run on any OS
        * Do not need NI software to be installed
        * Run as part of the build
    * System tests:
        * Call into driver runtimes, thus need NI software to be installed
            * This limits OS support to Windows
        * Will use device simulation, thus will *not* require NI hardware
* Avoid redundant coverage
    * We are *not* testing the driver runtimes
    * System tests should not re-test anything covered by unit tests

# Unit tests

## NI-FAKE

We have created Metadata for a fake driver called NI-FAKE (Python module nifake). The metadata contains functions and attributes covering each scenario that the code-generator needs to handle, such as:
    * Attributes for each type
    * Functions that return multiple values
    * Returning buffers of different types
    * Returning buffers using different memory allocation strategies
    * Functions with and without channel parameters
    * Etc.

The NI-FAKE Python bindings are generated at build time.

## mock_helper.py

As part of code-generation, for each driver we create ctypes_library.py.
Also, a helper class mock_helper.py is generated that allows us to easily mock the ctypes_library.py and then we can 

Testing individual drivers

TODO: finish