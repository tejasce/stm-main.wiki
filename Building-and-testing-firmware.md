Following is applicable to all firmware products (for STMicro boards) anywhere in the repo. Using [Zephyr's](https://www.zephyrproject.org) [hello_world](https://github.com/zephyrproject-rtos/zephyr/tree/main/samples/hello_world) application here as an example to build and load on [nucleo_f401re](https://www.st.com/en/evaluation-tools/nucleo-f401re.html) board. Currently, this app is specifically built for the nucleo_401re board. See its [makefile](https://github.com/tejasce/stm-main/blob/master/firmware/zephyr/hello_world/Makefile).

#### Building
```
# Enter build environment shell
$ make env

# Build hello_world application for nucleo_f401re board.
# Note that make build-target is formatted such as this: <path>[:<product>]
# where <product> is optional
$ make firmware/zephyr/hello_world
      [WEST] objs.firmware/firmware/zephyr/hello_world/nucleo_f401re/zephyr/zephyr.elf
             Logs: objs.firmware/firmware/zephyr/hello_world/nucleo_f401re/build.log
```
Zephyr applications are built using its special tool [west](https://docs.zephyrproject.org/latest/guides/west/index.html) which has its own build method. Its output is redirected to a log file instead of STDOUT for cleanliness and can be viewed with:
```
# tail -f objs.firmware/firmware/zephyr/hello_world/nucleo_f401re/build.log
```

#### Flashing on Linux build machine
Here's an easy-to-use make target to flash the aforementioned firmware binary using `st-flash` utility which is part of ST-Micro's [st-link tools](https://github.com/stlink-org/stlink):
```
# Firmware update from within "build environment shell".
# Note that, make flash-target is formatted such as this: <path>:<product>
# where <product> is _not_ optional
$ make firmware/zephyr/hello_world:hello_world.nucleo_f401re flash=1

# If multiple boards are attached then specify board using its <serial_number>
# which can be probed using "st-info --probe"
$ make firmware/zephyr/hello_world:hello_world.nucleo_f401re flash=1 DEV_SERIAL=<serial_number>
```

#### Flashing on OSX build machine
Same targets and method as above except that they need to run from outside the "build environment shell". [This is because docker cannot mount USB devices in a container on OSX.](https://devops.stackexchange.com/questions/4572/how-to-pass-a-dev-disk-device-on-macos-into-linux-docker/6076) This will also require that ST-Micro's [st-link tools](https://github.com/stlink-org/stlink) are manually built and installed on the OSX build machine and path to `st-flash` is also in `$PATH` environment variable.