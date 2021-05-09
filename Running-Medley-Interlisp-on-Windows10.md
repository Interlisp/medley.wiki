## Running Medley on Windows with WSL2


* Get [WSL2 for Windows](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

If you don't have / can't get the "preview release" then you will need:

1. Get the [Pengwin Linux Distro](https://www.microsoft.com/store/apps/9NV1GV1PXZ6P) from the Microsoft store.
2. Get an X-server for Windows. [VcXsrv](https://sourceforge.net/projects/vcxsrv/) is a good choice.


To get Medley, download the latest Medley and linux.x86_64 Maiko [release](https://github.com/interlisp/medley/releases),
saving, e.g., to your Downloads windows folder, and unpack into your Linux home directory:
```
tar xfz /mnt/c/Users/YOURLOGIN/Downloads/medley-VERSION.tgz
tar xvf /mnt/c/Users/YOURLOGIN/Downloads/maiko-VERSION.linux.x86_64.tgz
```

To run:
[Running Medley Interlisp](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp)

With the following caveats (again, if you don't have the preview release):

1. Make sure the X-server is running without access control,
2. With WSL2, the Linux system has its own IP address. You'll need to 
  `$ export DISPLAY=your.pc.ip.address:0
   where your.pc.ip.address is the IP address of the machine running the X server

These steps are unnecessary with the preview because it has its own X server and forwarding set up)
