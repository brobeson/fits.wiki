# Required Tools

Building fits requires two tools:

1. [CMake](https://cmake.org/download/)
1. A C++ compiler which implements C++17.

To build it, run CMake, then your compiler:

```bash
cmake path/to/repository
cmake --build .
```

## CMake Options

You can control a few aspects of the build by setting CMake options. These can
be set on the command line with the `-D` option, in the ccmake interface, or in
the CMake GUI.

This table summarizes the relevant options:

| Option | Default | Description |
|:---|:---|:---|
| `fits_enable_tests` | `on` | Build the tests included in the repository. |
| `fits_enable_asan` | `off` | If `BUILD_TESTING` and `fits_enable_tests` are on, this option will be available. Enabling this option will link the tests with Address Sanitizer for dynamic memory analysis. There are two cases when this should be disabled: if you plan to run the tests through Valgrind, and for release builds to be installed. |
