# OpenArena build of Quake3e

In the old days the OpenArena engine was the [ioquake3](https://github.com/ioquake/ioq3) engine with a number of patches applied. These can still be found in the svn repo.

The goal of this project is to take the [Quake3e](https://github.com/ec-/quake3e) engine and apply patches to make it work out of the box with OpenArena including the current gamecode.

This repo contains the scripts and patches needed to do that.

It can be very useful if you need compatibility with newer Linux versions.

The binary files can be compiled with docker to maximize the reproducibility.

This repo is mostly maintained with AI but has been asked to not do any modification to the code except for the minimal needed to make it compatible.

LLMs are very verbose and bloated and the LLM readme can be found in [README4AI.md](README4AI.md).

## Building

More details can be found in the AI readme.
```
DOCKER_BUILDKIT=1 docker build -o dist-docker .
```
This will place the in `dist-docker`.