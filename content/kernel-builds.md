---
title: An experiment that builds Linux 2.18x faster
description: linux-prelude lets the compiler read shared files once. The three published measurements, how to repeat them, and the limits.
layer: 6
share: kernel-builds
shareAlt: An experiment that builds Linux 2.18x faster. linux-prelude, own experiment, not part of Linux.
---
## The idea

Linux is thousands of source files. They ask for the same shared files, called headers, again and again, and the compiler reads them each time. [linux-prelude](https://github.com/adios-404/linux-prelude) has the compiler read a chosen list of headers once and keep the result.

If a file can’t be compiled that way, it is compiled the normal way.

## The measurements

Each row is a clean build on GitHub’s own machines, done three times each way in turn. The middle time counts.

| Build of Linux v7.4-rc6 with Clang | Normal | With linux-prelude | Faster |
|---|---|---|---|
| x86-64, 30 headers ([run](https://github.com/adios-404/linux-prelude/actions/runs/49745075709)) | 525.0 s | 241.0 s | 2.18x |
| x86-64, 23 headers ([run](https://github.com/adios-404/linux-prelude/actions/runs/49755492603)) | 687.0 s | 348.1 s | 1.97x |
| arm64, 23 headers, no modules ([run](https://github.com/adios-404/linux-prelude/actions/runs/49921360843)) | 595.2 s | 244.6 s | 2.43x |

The machines differ in speed, so compare within a row, not between rows. All times are in the [project’s results](https://github.com/adios-404/linux-prelude#result).

## Is the result the same?

In the 30-header build, 842 compiled files are identical to the byte. 1,716 differ only in numbers the compiler adds to internal names. None differs without an explanation ([results](https://github.com/adios-404/linux-prelude#result)).

## Repeat it

On a quiet x86-64 Linux machine, after [the setup](https://github.com/adios-404/linux-prelude#run-the-comparison):

```
./run.sh check 30-trace --smoke
./run.sh measure 30-trace
```

The first line is a short check, the second the full measurement.

## What it doesn’t do

- It is Aditya’s own experiment. Linux has not adopted it.
- It is about clean builds with Clang. Small builds can get slower.
- Changing one of the headers can mean compiling more files again than before.
- The measurement builds Linux. It does not start it.
