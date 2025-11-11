## Auto-formatters
### In Python
We use [Black](https://github.com/psf/black), with `--line-length 100`


### In C++
We use [clang-format](https://clang.llvm.org/docs/ClangFormat.html).

All of the options are found inside of the `.clang-format` file. LLVM's format is the base, with some specific overridden options:
- `UseTab: Never`: Always forces spaces for indentation
- `IndentWidth: 4`: Use 4-space standard for indentation
- `IndentPPDirectives: AfterHash`: Indent preprocessor directives after their '#'


## Build Systems
### In Python
[scikit-build-core](https://github.com/scikit-build/scikit-build-core) is used to bridge the gap between a Python end-user trying to `pip install x` and CMake manually compiling dynamic libraries. It makes installation of the library a simple 1-step process for most users.

### In C++
[CMake](https://cmake.org/) is the tool that generates files for OS-specific compilation of source code. It has great compatibility with pybind11 and scikit-build-core.