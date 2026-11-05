# `lk_filesystem` - Understanding and writing a *filesystem*

This wiki has for goal to document the `lk_filesystem` project, which is a basic *filesystem* written in C from scratch.

## What you will find in this wiki

A documentation of the `lk_filesystem` 42's project, that imply understanding the *filesystem* concept, and how to implement it in C.
Each notions and concepts will be explained as much understandable as possible, with sources and references to support the explanations and further reading.

## Important note

In this wiki, we'll see how a *filesystem* works in *Linux* and essentially see how `ext4` works for learning how a *filesystem* works. So consider this wiki is *Linux* oriented, everytime we talk about "how a *filesystem* works", keep in mind that we are talking about *Linux* and `ext4` in particular.

## Requirements

- Personnally, I use my own [*Linux From Scratch*](https://www.linuxfromscratch.org/lfs/view/systemd/) distribution as a development environment, if you're curious, check my [`ft_linux`](https://github.com/Nimpoo/ft_linux) repository, which is a project that I made to build a [*Linux From Scratch*](https://www.linuxfromscratch.org/lfs/view/systemd/) with a guide (at the wiki section) to build it.
- I use [*QEMU*](https://www.qemu.org/) for emulate my *LFS* into a virtual machine.

## About the *Sources* section

TODO: *Had to explain how to read the sources, sometimes the doc forward to the `ext4` usage, and it can be useful but confusing because we have to not see how `ext4` works, I have to clarified that*

## Summary

>Not definitive

- [I - What is a *filesystem*?](https://github.com/Nimpoo/lk_filesystem/wiki/I-%E2%80%90-What-is-a-filesystem%3F)
- [II - Virtual File System (VFS)](https://github.com/Nimpoo/lk_filesystem/wiki/II-%E2%80%90-Virtual-File-System-(VFS))

>To be continued…
