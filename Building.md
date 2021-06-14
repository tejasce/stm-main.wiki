On `Linux` build machines, it should work OOTB. For `OSX` build machine, see this [link](https://github.com/tejasce/stm-main/wiki/Building-on-OSX).

Try `make help` for info on all the user facing build targets.

#### Build environment in a container
The build environment for repo is version controlled within the repo and is implemented using a [Dockerfile](https://github.com/tejasce/stm-main/blob/master/build/Dockerfile.buildenv). Once the build environment docker image is created, source is built in "build environment shell". This makes the build environment agnostic to OS of the build machine.

#### Building the build environment
To build the build environment, use `make env`. This step takes a quite a while [depending upon hardware resources] since it supports building many different sources [C/C++, Firmware (i.e. CMSIS, FreeRTOS, Zephyr), rust-crates, ROS1/2] on either `Intel` or `ARM64` build machine.

After building the build environment, `make env` creates and enters a BASH shell [which can be exited with `^D` or `exit`] where the entire repo can be built.

#### Building the source
The default goal builds all sources (excluding `ROS`) for the target runtime platform same as build machine. To build inside "build environment shell",
```
make -j $(nproc)
```

To build for a different target runtime,
```
make -j $(nproc) ARCH=x86_64      # only supported on x86_64 build machine
make -j $(nproc) ARCH=aarch64
make -j $(nproc) ARCH=arm
```