I'm not sure what systems this works on, please report your experience

```
cd your.path.to/maiko

git checkout experiment-yield-subr
git pull --rebase

cd bin
./makeright x
```
```
cd your.path.to/medley
git checkout master
git pull
./run-medley -full
```
Now right click in the background, select "Exec" and slide out to the right and pick Interlisp.
Type in the following (using the "caps lock" key will help:
```

(DEFINEQ (BACKGROUND-YIELD (LAMBDA () (SUBRCALL #o322 833333) (SUBRCALL CAUSE-INTERRUPT)]
(CL:COMPILE 'BACKGROUND-YIELD)
(NCONC1 BACKGROUNDFNS 'BACKGROUND-YIELD)
(SYSOUT "/WHEREVER-YOU-WANT.SYSOUT")
```