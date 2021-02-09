As an experiment, we've set up a way to use Medley Interlisp via a pre-built Docker configuration. As part of the experiment,  we've set  up a docker container that contains Xvnc (a kind of protocol gateway) so you would just need a VNC client.

If this is your first time working with Docker, you'll want to [install it](https://docs.docker.com/get-docker/) before continuing.

You'll also need a modern VNC client; [TightVNC](https://www.tightvnc.com/) works well.

Next, you can either pull a prebuilt image or build from scratch:

### Using a prebuilt image (recommended)

1. `$ docker run -p 5900:5900 interlisp/medley`
2. Run a VNC viewer and connect to `localhost`.

### Building from scratch
(this stopped working, see https://github.com/Interlisp/medley/issues/177)

1. Pull the latest Medley repo.
2. `$ cd medley`
4. `$ docker build . -t interlisp/medley`
5. And then as above.

### Tuning the build

Many of the files in this repo aren't relevant to the Docker container and don't need to be included or are already packaged in the inits we include. That's what `.dockerignore` is for: if you spot a file/directory that shouldn't be included, add it to `.dockerignore` and submit a PR.