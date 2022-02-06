There are several different ways of running Medley Interlisp:
 - Interlisp Online
 - Medley in a Docker Container
 - Download and install a release
 - Build from sources

## Interlisp Online

For the minimum amount of setup, the online version is a good starting place. [Interlisp Online](https://online.interlisp.org) provides access to a version of Medley running in the cloud.  All that is needed to get started is to create an account - simply an email address and password.  Once an account has been created you can log in and start a Medley Interlisp session.

Sessions are preserved for an indefinite time (we haven't worked out for how long -- after 30 days of inactivity?). But it should be good for experimenting and introducing yourself to the environment.  Anything you create in the online environment should be treated as transient.  If you're interested in developing and experimenting with Lisp programs then you will want to investigate other options.  But, for a first foray into Interlisp this is the ideal starting place.

## Medley in a Docker Container

If you are already familiar with running Docker Desktop, this option may appeal. In addition to a running Docker Desktop, you will need to install a VNC viewer.  The VNC Viewer allows Windows to interact with the Medley instance running in Docker it supports the windowing system and communicating your input to Medley.

The instructions for this configuration are located at [Running Medley Interlisp with Docker](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-with-Docker).

Medley in Docker has a copy of the Medley system within the Docker container.  Whenever you install a new version of the Medley Docker container you get a fresh system, all previous work is replaced by a vanilla image.  This can provide an excellent method of experimenting. Docker lets you mount directories on your local file system.

If you don't have Docker or don't want to install it are interested in investigating and modifying the Medley system itself you should consider running Medley in WSL2.

## Medley Running in WSL2

The final option, running in WSL2, requires installing both Maiko, the underlying engine, and Medley.  This option requires some familiarity with Linux and running Linux within Microsoft's WSL environment.  In addition, if you aren't running Windows 11, you may need to install an X11 server within your Windows environment: two free servers that are known to work are [Cygwin/X](https://x.cygwin.com) and [XMing](http://www.straightrunning.com/XmingNotes/) (the 6.9 release is old but usable).

The instructions for installing Maiko and Medley can be found at [Running on Win](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-on-Windows10).
