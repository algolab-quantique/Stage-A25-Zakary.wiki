## Auto-formatters
### In Python
We use [Black](https://github.com/psf/black), with `--line-length 100`


### In C++
We use [clang-format](https://clang.llvm.org/docs/ClangFormat.html).

All of the options are found inside of the `.clang-format` file. LLVM's format is the base, with some specific overridden options:
- `UseTab: Never`: Always forces spaces for indentation
- `IndentWidth: 4`: Use 4-space standard for indentation
- `IndentPPDirectives: AfterHash`: Indent preprocessor directives after their '#'
