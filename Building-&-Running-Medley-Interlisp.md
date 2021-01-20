Medley Interlisp is open-source and may be obtained from GitHub.  It is
currently portable to Linux and Apple MacOS systems. as well as Windows using WSL.
The core is written in portable C but the system depends on the
X11 system for its display.

# Building The System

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

### Mac

Building for the Mac requires an X-Server.  An X-server for x86 can be freely obtained 
at @uref{https://www.xquartz.org/}.  Download and install it.

After that, Maiko build just like it does on Linux:

```
$ cd maiko/bin
$ ./makeright x
```

## Running The System

The system can be run by typing:
```
$ medley/run-medley
```

Or, if you wish to start Medley up with a particular image:

```
$ cd medley
$ ./run-medley <image-file-name>
```

Once the system comes up, give it a few seconds to initialize.

The first time the system is run it loads the system image that comes
with the system.  When you exit the system (or "do a `SaveVM`" menu option)
the state of your machine is saved
in a file named `~/lisp.virtualmem`.  Subsequent system startups 
load the `~/lisp.virtualmem` image by default.

### Exiting The System

The system may be exited from the Interlisp prompt by typing:

```
(LOGOUT)
```

Or from the Common Lisp prompt with:
```
(IL:LOGOUT)
```
When you logout of the system, Medley automatically creates a binary
dump of your system located in your home directory named
``lisp.virtualmem''. The next time you run the system, if you don't
specify a specific image to run, Medley restores that image so that
you can continue right where you left off.

