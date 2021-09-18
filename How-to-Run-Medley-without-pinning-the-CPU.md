Interlisp-D was originally designed with a "busy wait" scheduler, which keeps the Lisp process busy at all times.
On some machine configurations, this isn't so good.

Support is in the latest Maiko.

Soon this will be in the standard Medley release, but until then:
 
```
(DEFINEQ (BACKGROUND-YIELD (LAMBDA () (SUBRCALL YIELD 833333) (SUBRCALL CAUSE-INTERRUPT]
(COMPILE 'BACKGROUND-YIELD)
(NCONC1 BACKGROUNDFNS 'BACKGROUND-YIELD)
```
