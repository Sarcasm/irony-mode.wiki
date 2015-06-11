## What is this page?
This page gives you how to use irony-mode on arduino-mode.

## Prerequisite
You need to prepare irony-mode and arduino-mode.
You can see the instruction [here](https://github.com/Sarcasm/irony-mode) to install irony-mode.

arduino-mode can install both MELPA and el-get,
Using MELPA
`M-x package-install RET arduino-mode RET`
Using el-get
`M-x el-get-install RET arduino-mode RET`

## Emacs configuration
To use `irony-mode` in `arduino-mode`, you need some configuration.

```lisp
(add-to-list 'irony-supported-major-modes 'arduino-mode)
(add-to-list 'irony-lang-compile-option-alist '(arduino-mode . "c++"))

;; Turn-on irony-mode on arduino-mode (on .ino file).
(add-hook 'arduino-mode-hook 'irony-mode)
```

and then make .clang_complete file to your arduino development directory to allow Arduino's include path directory.

Below text is the content of .clang_complete, but please change the path to your Arduino IDE's path.
(On windows, you need use \ instead of /)

```txt
-I/home/username/path/to/your/arduino-1.6.3/hardware/arduino/avr/cores/arduino/
-I/home/username/path/to/your/arduino-1.6.3/hardware/tools/avr/include/
-I/home/username/path/to/your/arduino-1.6.3/hardware/arduino/avr/libraries/
-include
/home/username/path/to/your/arduino-1.6.3/hardware/arduino/avr/cores/arduino/Arduino.h
```

That's it!

After reboot your Emacs, you will see irony-mode's auto-complete function on arduino-mode.

## C/C++ related package
[irony-eldoc](https://github.com/ikirill/irony-eldoc) : eldoc support for irony-mode
[company-c-headers](https://github.com/randomphrase/company-c-headers) : auto-complete support for header files
[cpp-auto-include](https://github.com/syohex/emacs-cpp-auto-include) : insert include directive automatically