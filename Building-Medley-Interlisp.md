Medley Interlisp is open-source and may be obtained from GitHub.  It is
currently portable to Linux and Apple MacOS systems, as well as Windows using WSL.
The core is written in portable C but the system depends on the
X11 system for its display.

## Obtaining The System

The system comes in two parts.  The first is the C-based
virtual machine [maiko](https://github.com/Interlisp/maiko).

The remainder of the system may be obtained from
the [medley](https://github.com/Interlisp/medley) repository.

Once the system has been cloned (or downloaded and zip file contents extracted), you should have two directories named `maiko` and `medley`. Maiko can be built with one command. Medley has both images (SYSOUT) files plus all the other sources and documents to modify or build more.

Medley's Maiko can be built with the following commands:

```
$ cd maiko/bin
$ ./makeright x
```
* If you prefer using `gcc` over `clang`, you will need to edit the makefile for your configuration and comment out the line (with a #) that defines `CC` for `clang` and uncomment the line (delete the #) for the line that defines `CC` for `gcc`. For example, Linux on a 64-bit x86 will use `makefile-linux.x86_64-x`.
* There is a cmake configuration (TBD)
* Running on MacOS requires an X server, and building on a Mac requires X client libraries.
An X-server for x86 can be freely obtained at https://www.xquartz.org/. For the new arm64 MacOS 11, you'll need https://x.org which you can get via MacPorts or Brew.
