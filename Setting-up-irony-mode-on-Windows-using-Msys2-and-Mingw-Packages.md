Configuration: Windows native Emacs, [Msys2](http://sourceforge.net/projects/msys2/), and MinGW packages.

clang and cmake were installed through Msys2/MinGW's pacman and are at standard locations. These are the steps taken to get irony-mode to work.

1. Git clone irony-mode.

1. Open a mingw{32, 64} shell. ```cd``` into the irony-mode ```server``` sub-directory, ```mkdir build``` as the project requires out of source build.

1. Read this [issue](https://github.com/Sarcasm/irony-mode/issues/129). If it is not fixed yet then rename Commands.def to get the linker to work.

1. The find module that comes with this project should be able to find libclang, which is called clang.dll in MinGW Packages.

   ```
   cd build
   cmake -G "MSYS Makefiles" ..
   make -j 4
   ```

1. Install irony-mode through MELPA. In ```.emacs.d``` directory, ```mkdir irony```, ```mkdir irony/bin```. ```cp``` the server executable built in last step to the bin directory just created.

1. Make sure the path to clang.dll is in emacs' exec_path and shell PATH. Note that the emacs here is Windows native. Following is what is in my ```site-start.el```:

   ```el
   (setenv "PATH"
           (concat
            "C:\\alt\\msys32\\usr\\bin" ";"
            "C:\\alt\\msys32\\mingw32\\bin" ";"
            (getenv "PATH")
            )
   )
   (setq exec-path (append '("c:/alt/msys32/usr/bin" "c:/alt/msys32/mingw32/bin")
                           exec-path))
   ```
