If you have Docker for Windows, try [Running on Docker](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-with-Docker).

## Running Medley on Windows with WSL2

Get a Windows X server; for example, [Xming](https://sourceforge.net/projects/xming/). Installing the default options will do.

Run a WSL2 distro, e.g., Ubunto or WLinux. [Build](https://github.com/Interlisp/medley/wiki/Building-Medley-Interlisp) and [Run]
(https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp) with the following caveats:

* With WSL, the Linux system has its own IP address. You'll need to 

`$ export DISPLAY=your.pc.ip.address:0`

 where your.pc.ip.address is the IP address of the machine running the X server.
