Medley Interlisp is open-source and may be obtained from GitHub.  It is
currently portable to Linux and Apple MacOS systems, as well as Windows using WSL.
The core is written in portable C but the system depends on the
X11 system for its display.

## Obtaining The System

The system comes in two parts.  The first is the C-based
virtual machine [maiko](https://github.com/Interlisp/maiko).

The remainder of the system may be obtained from
the [medley](https://github.com/Interlisp/medley) repository.

Once the system has been cloned (or downloaded and zip file contents extracted), you should have two directories named
`maiko` and `medley`.

### Linux 
On Linux, the system may be built with the following commands:

```
$ cd maiko/bin
$ ./makeright x
```
Notes:

* If you prefer using `gcc` over `clang`, you will need to edit the makefile for your configuration and comment out the line (with a #) that defines `CC` for
`clang` and uncomment the line (delete the #) for the line that
defines `CC` for `gcc`. For example, Linux on a 64-bit x86 will use `makefile-linux.x86_64-x`.
* There is a cmake configuration (TBD)

This creates the virtual machine in the `maiko/linux.x86_64` directory.

### Mac (x86)

Building for the Mac requires an X-Server.  An X-server for x86 can be freely obtained 
at @uref{https://www.xquartz.org/}.  Download and install it.

After that, Maiko builds just like it does on Linux:

```
$ cd maiko/bin
$ ./makeright x
```

### MacOS 11

From Issue #69 Update build files for M1 Mac

The process is similar _except_ for the X client libraries. XQuartz has moved on to https://x.org which you can get through MacPorts.

* uninstall XQuartz if you ever installed it (Drag icon to trash and empty trash. You may need to `rm -rf /opt/X11` also). 
* install MacPorts (for arm64)
* sudo port install xorg   #  You might be able to get away with just "xorg-server"

then build maiko as above.
