bazel
---
I am a big fan of `bazel`. Its simplicity, flexibility, likeness to `make` and overall philosophy for its creation just makes sense. And it is my default tool when working on a new repo. In fact, my private repos use `Bazel`. However.

make
---
As systems software guy, I have worked longer on Makefile based projects. Also in the beginning, only firmware projects were to be hosted. As new things came along, there was little barrier to accommodate them within the original intended framework (i.e. `make` rule for each individual product to be supported). My bazel is quite good but I had doubts whether I would be able to do the same with it [e.g. hosting ROS + FreeRTOS + zephyr + kmod (future support) in the same repo]. Makefiles also allows to orchestrate things in whatever order and whatever design with very little effort. As for dependency management, my work with bazel has helped implement makefiles better and, I think, they are working as expected.

cmake
---
It's an awesome tool.