Medley Interlisp was originally designed with a "busy wait" scheduler, which keeps the Lisp process busy at all times.
This isn't so good for many. We're experimenting with a permanent solution but this is a temporary workaround.

We're not sure what systems this works on, please report your experience

```
cd your.path.to/maiko
git pull
git checkout experiment-yield-subr
```
(no need to pull or rebase really)

```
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
(SETQ \INITSUBRS (CONS '(YIELD #o322) \INITSUBRS))
(DEFINEQ (BACKGROUND-YIELD (LAMBDA () (SUBRCALL YIELD 833333) (SUBRCALL CAUSE-INTERRUPT)]
(COMPILE 'BACKGROUND-YIELD)
(NCONC1 BACKGROUNDFNS 'BACKGROUND-YIELD)
(SYSOUT "/WHEREVER-YOU-WANT.SYSOUT")
```