@blakemcbride writes

copy lde and ldex to /usr/local/bin
copy the medley directory tree to /usr/local/share/medley
```
export MEDLEYDIR=/usr/local/share/medley
export LDEINIT=/usr/local/share/medley/greetfiles/SIMPLE-INIT
lde /usr/local/share/medley/loadups/xfull35.sysout
```
After that,

lde by itself from anywhere is all that’s needed.

Then from within Medley you can type: (CNDIR "my-project-path")

All of your SYSOUTs and MAKEFILES will go to your project directory.

Of course, what's at MEDLEYDIR can be copied somewhere local if you want to edit Medley itself.

--blake
