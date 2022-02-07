*DRAFT -- This page is currently being revised.*

## Requirements

 - Windows 10 *or* Windows 11
 - Windows Subsystem for Linux Enabled.  [Installing WSL](https://docs.microsoft.com/en-us/windows/wsl/install).
 - An installed Linux distribution.  The following distros have been tested:
   - [Pengwin Linux Distro](https://www.microsoft.com/store/apps/9NV1GV1PXZ6P)
   - [Ubuntu Linux Distro](https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6)
 - Windows 10 Additional Requirements
   - An X Server installed and running in Windows.  The following X Servers have been tested:
     - [VcXsrv](https://sourceforge.net/projects/vcxsrv/)
     - [TightVNC Version 2.8.63 or higher](https://www.tightvnc.com/download.php)

### Installing Medley via an Install script

*tbd*

### Manual Installation of Medley

Working in your Linux distribution, create a `medley` directory for installation:

```
cd ~
mkdir medley
```

#### Install Maiko

1. Find the latest Maiko release at [Latest Release](https://github.com/Interlisp/maiko/releases/latest)
2. Download the **linux.x86_64** tarfile, `maiko-VERSION-linux.x86_64.tgz`, were VERSION is the release date in the format of yymmdd
3. Untar the file and copy the contents into your **medley** directory
```
tar xvf /mnt/c/Users/YOURLOGIN/Downloads/maiko-VERSION-linux.x86_64.tgz -C medley
```

Upon completion, the **medley** directory should have one subdirectory in it:

```
$ ls medley
maiko
```

#### Install Medley

1. Find the latest Medley release at [Medley Release](https://github.com/Interlisp/medley/releases/latest)
2. Medley is delivered in 2 files:
    - medley-VERSION-loadups.tgz
    - medley-VERSION-runtime.tgz
3. Download both of these files
4. Untar the files.  Each file contains a directory called **medley**.  Copy the contents of that directory into your **medley** directory
```
tar xfz /mnt/c/Users/YOURLOGIN/Downloads/medley-VERSION-loadups.tgz
tar xfz /mnt/c/Users/YOURLOGIN/Downloads/medley-VERSION-runtime.tgz
```

When completed the Medley directory should look like this:
```
$ ls -l medley
total 104
drwxr-xr-x 4 wstumbo wstumbo  4096 Dec  2 22:30 docs
drwxr-xr-x 7 wstumbo wstumbo  4096 Dec  2 22:30 fonts
drwxr-xr-x 2 wstumbo wstumbo  4096 Dec  2 22:30 greetfiles
drwxr-xr-x 3 wstumbo wstumbo  4096 Dec  2 22:30 internal
drwxr-xr-x 4 wstumbo wstumbo 12288 Dec  2 22:30 library
drwxr-xr-x 5 wstumbo wstumbo 36864 Dec  2 22:31 lispusers
drwxr-xr-x 2 wstumbo wstumbo  4096 Dec  2 22:30 loadups
drwxr-xr-x 4 wstumbo wstumbo  4096 Dec  2 22:13 maiko
-rw-r--r-- 1 wstumbo wstumbo  5463 Nov 29 14:01 run-medley
drwxr-xr-x 2 wstumbo wstumbo  4096 Dec  2 22:31 scripts
drwxr-xr-x 2 wstumbo wstumbo 20480 Dec  2 22:31 sources
```

### Running Medley
[Running Medley Interlisp](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp)

***
*Are these comments still applicable?*
With the following caveats (again, if you don't have the preview release):

1. Make sure the X-server is running without access control,
2. With WSL2, the Linux system has its own IP address. You'll need to 
  `$ export DISPLAY=your.pc.ip.address:0
   where your.pc.ip.address is the IP address of the machine running the X server
