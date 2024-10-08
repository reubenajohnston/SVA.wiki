# Remote debugging with gdbserver and Eclipse

The CONOP is: Install gdbserver and run the executable using gdbserver and the commands below. Then, setup Eclipse for a remote gdb target debug configuration and it will attach to the session running in the gdbserver when you debug.
 * Terminal 1 run the server
    ```
    $ gdbserver --startup-with-shell --disable-randomization :2345 RigelEngine -s data
    ```
* Terminal 2 run eclipse and initiate remote gdb target (manual setup launcher configuration)