# Useful gdb commands
* get mapped addresses (includes shared libraries)
    ```
    (gdb) info proc mappings
    ```
* get VM space base addresses of sections
    ```
    (gdb) maintenance info sections
    ```
* query address for symbol
    ```
    (gdb) info symbol <address>
    ```
# Useful `~/.gdbinit`
```
set disable-randomization on
set disassembly-flavor intel
```

# Remote debugging with gdbserver and Eclipse
$ sudo apt-get install gdbserver
## gdbserver from Eclipse
The CONOP is: Setup Eclipse for a C/C++ Remote debug configuration and it will setup gdbserver and the application for you.

## gdbserver from shell
The CONOP is: Install gdbserver and run the executable using gdbserver. and the commands below. Then, setup Eclipse for a remote gdb target debug configuration and it will attach to the session running in the gdbserver when you debug.
* Terminal 1 run the server
    ```
    $ gdbserver --startup-with-shell --disable-randomization :2345 RigelEngine -s data
    ```
* Terminal 2 run eclipse and initiate remote gdb target (manual setup launcher configuration)

The HW3-5 binaries might need to run from the host and not in your Docker development container that is running gdb in Eclipse.  For these, run the binary in gdbserver from the host and remotely attach to it from gdb in Eclipse running in the container.