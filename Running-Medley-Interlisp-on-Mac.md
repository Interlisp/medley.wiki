From a Terminal window, follow the [Building](https://github.com/Interlisp/medley/wiki/Building-Medley-Interlisp) and [Running](https://github.com/Interlisp/medley/wiki/Running-Medley-Interlisp) instructions.

### Middle-mouse tweak

if you don't have a 3-button mouse (wheel = middle mouse)
you can enable FN-left to be middle. Run in a terminal:

```sh
defaults write org.macosforge.xquartz.X11 enable_fake_buttons -boolean true
defaults write org.macosforge.xquartz.X11 fake_button2 fn
defaults write org.macosforge.xquartz.X11 fake_button3 none
```

To turn the settings back to the original default values do:

```sh
defaults write org.macosforge.xquartz.X11 enable_fake_buttons -boolean false
defaults delete org.macosforge.xquartz.X11 fake_button2
defaults delete org.macosforge.xquartz.X11 fake_button3
```