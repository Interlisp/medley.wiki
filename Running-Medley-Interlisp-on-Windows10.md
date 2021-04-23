If you have Docker for Windows, try [Running on Docker](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-with-Docker).

## Running Medley on Windows with WSL2

Get a Windows X server; for example, [Xming](https://sourceforge.net/projects/xming/). Installing the default options will do.

Get [WSL2 for Windows](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-on-Windows10)


Run a WSL2 distro; [Ubuntu 20.04 LTS](https://www.microsoft.com/store/apps/9n6svws3rx71) is a good choice.
With Ubuntu you can run a [release](https://github.com/interlisp/medley/releases) or [Build](https://github.com/Interlisp/medley/wiki/Building-Medley-Interlisp) and [Run](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp) with the following caveats:

* With WSL, the Linux system has its own IP address. You'll need to 

`$ export DISPLAY=your.pc.ip.address:0`

 where your.pc.ip.address is the IP address of the machine running the X server.
