Suppose you want to debug something in `os/kernel/src/kernel.c`.

First you need to tell the compiler to include debugging information in your binary, to do this you need to find the makefile that coresponds to the source you are editing, in this case its `os/kernel/makefile`. Then just add `MODE=debug` to the top of your makefile.

Then you can start debugging by pressing F5 and inputing your desired binary .elf in this case it will be `os/kernel/bin/kernel.elf`.

Happy debugging!