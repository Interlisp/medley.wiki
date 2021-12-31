There are several different ways of running Medley and experiencing the Interlisp environment.  Which method is best depends on your goals and the amount of effort you want to put into installing and maintaining the software.

Medley is currently supported in the following configurations:
 - Interlisp Online Medley
 - Medley in a Docker Container
 - Medley running in WSL2
 
 In addition, there are experimental efforts to get the Medley ecosystem running in Windows, however none of these efforts has released a stable prototype.

## Interlisp Online

For those wanting to experience the Medley environment with the minimum amount of setup, the online version is the best starting place. [Interlisp Online](https://online.interlisp.org) provides access to a version of Medley running in the cloud.  All that is needed to get started is to create an account - simply an email address and password.  Once an account has been created you can log in and start a Medley Interlisp session.

Sessions are preserved for a short period of time (_30 day?_) making it ideal for experimenting and introducing yourself to the environment.  Anything you create in the online environment should be treated as transient.  If you're interested in developing and experimenting with Lisp programs then you will want to investigate other options.  But, for a first foray into Interlisp this is the ideal starting place.

## Medley in a Docker Container

A more advanced option is to run the Dockerized version of Medley.  If you are already familiar with running Docker containers on your Windows system this option may appeal to you.  The two major requirements to using the Docker version are having Docker Desktop running and installing a VNC viewer in Windows.  The VNC Viewer allows Windows to interact with the Medley instance running in Docker it supports the windowing system and communicating your input to Medley.

The instructions for this configuration are located at [Running Medley Interlisp with Docker](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-with-Docker).

The current version of Medley in Docker keeps the whole Medley system within the Docker container.  Whenever you install a new version of the Medley Docker container you get a fresh system, all previous work is replaced by a vanilla image.  This can provide an excellent method of experimenting.  However, if you are interested in investigating and modifying the Medley system itself you should consider running Medley in WSL2.

## Medley Running in WSDL2

The final option, running in WSDL2, requires installing both Maiko, the underlying engine, and Medley.  This option requires familiarity with Linux and running Linux with in Microsoft's WSDL environment.  In addition, if you are running Windows 10, you will need to install a VNC Server within your Windows environment.  The benefit is complete access to Medley, you can experiment with the underlying code base, create new extensions and experience the full range of options that were available to the original Interlisp developers.

The instructions for installing both Maiko and Medley can be found at [Running on Win](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp-on-Windows10).
