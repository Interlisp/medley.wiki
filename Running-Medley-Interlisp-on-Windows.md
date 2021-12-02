*DRAFT -- This page is currently being revised.*

## Requirements

 - Windows 10 *or* Windows 11
 - Windows Subsystem for Linux Enabled.  [Installing WSL](https://docs.microsoft.com/en-us/windows/wsl/install).
 - An installed Linux distribution.  The following distros have been tested:
   - [Pengwin Linux Distro](https://www.microsoft.com/store/apps/9NV1GV1PXZ6P)
   - [Ubuntu Linux Distro](https://www.microsoft.com/en-us/p/ubuntu/9nblggh4msv6)
 - Windows 10 Additional Requirements
   - An X Server.  The following X Servers have been tested:
     - [VcXsrv](https://sourceforge.net/projects/vcxsrv/)
     - [TightVNC Version 2.8.63 or higher](https://www.tightvnc.com/download.php)

### Install Maiko

Maiko must be installed in your Linux distro.


### Install Medley

Download the latest Medley [release](https://github.com/interlisp/medley/releases).  Medley is provided in two parts:
 - medley-yymmdd-loadups.tgz
 - medley-yymmdd-runtime.tgz

The current versions and urls to download them can be retrieved using this `curl` script:
```bash
curl -s https://api.github.com/repos/interlisp/medley/releases/latest | jq -r ".assets[] | select(.name | test(\"medley-[0123456789]{6}\")) | .browser_download_url"
```



### Running Medley
[Running Medley Interlisp](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp)


Download the latest Medley and linux.x86_64 Maiko [release](https://github.com/interlisp/medley/releases),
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
