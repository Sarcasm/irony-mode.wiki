It looks like the LLVM package from Homebrew **may** be broken as found by [issue #135](https://github.com/Sarcasm/irony-mode/issues/135#issuecomment-62843253).

The error appears as follow:

```
CMake Warning at cmake/CheckLibClangBuiltinHeadersDir.cmake:87 (message):
  CheckLibClangBuiltinHeadersDir: unsupported configuration, please report.



    Check with args: -isystem;"/usr/local/Cellar/llvm/3.5.0/lib/clang/3.5.0/include";/Users/Chester/.emacs.d/irony/build/CMakeFiles/CMakeTmp/check-libclang-stddef.cpp
    Check output:
      dyld: Library not loaded: @rpath/libLLVM-3.5.dylib
    Referenced from: /usr/local/opt/llvm/lib/libclang.dylib
    Reason: image not found

  SIGTRAP

```

The fix found in this issue is to do:

```
$ cd /usr/local/opt/llvm/lib
$ sudo install_name_tool -change @rpath/libLLVM-3.5.dylib /usr/local/opt/llvm/lib/libLLVM-3.5.dylib /usr/local/opt/llvm/lib/libclang.dylib
```

Please refer to this page the [Homebrew issue #34169](https://github.com/Homebrew/homebrew/issues/34169) to track this problem.