Medley Interlisp is open-source and may be obtained from GitHub.  It is
currently portable to Linux and Apple MacOS systems, as well as Windows using WSL.
The core is written in portable C but the system depends on an
X11 system for its display.

## Obtaining The System


The system comes in two parts.  The first is the C-based
virtual machine [maiko](https://github.com/interlisp/maiko).

The remainder of the system is OS / architecture independent.
the [medley](https://github.com/interlisp/medley) repository.

You can now load Medley Interlisp from a [release](https://github.com/interlisp/medley/releases)
without building anything, For more notes, see the release description.


Once the system has been cloned (or downloaded and tgz file contents extracted), you should have two directories named `maiko` and `medley`. Maiko can be built with one command. Medley has both images (SYSOUT) files plus all the other sources and documents to modify or build more.

See [The Maiko README](https://github.com/Interlisp/maiko/blob/master/README.md) for current build instructions.