## Running Medley on Windows with WSL2


Get [WSL2 for Windows](https://docs.microsoft.com/en-us/windows/wsl/install-win10)

Get the [Pengwin Linux Distro](https://www.microsoft.com/store/apps/9NV1GV1PXZ6P) from the Microsoft store.

Get an X-server for Windows. [VcXsrv](https://sourceforge.net/projects/vcxsrv/) is a good choice.

Download the latest Medley and linux.x86_64 Maiko [release](https://github.com/interlisp/medley/releases),
saving, e.g., to your Downloads windows folder, and unpack into your Linux home directory:
```
tar xfz /mnt/c/Users/YOURLOGIN/Downloads/medley-VERSION.tgz
tar xvf /mnt/c/Users/YOURLOGIN/Downloads/maiko-VERSION.linux.x86_64.tgz
```

To run Medley Interlisp, make sure the X-server is running

[Run](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp) with the following caveats:

* With WSL, the Linux system has its own IP address. You'll need to 

`$ export DISPLAY=your.pc.ip.address:0`

 where your.pc.ip.address is the IP address of the machine running the X server.
