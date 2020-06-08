Building Macaulay2 is often &mdash; in my experience &mdash; a quite difficult task in and of itself. Not because it should be, but because it happens to be. This document outlines some common issues and the steps that seem to work best for me.

## Build the Old Way

Build the dependencies *once* using `automake`. From `M2/M2/BUILD/deps` do
```
gmake dev-tools
gmake -f Makefile
../../configure --enable-download --enable-readline
gmake
```
This builds Macaulay2 the old way. More importantly for us, it builds its dependencies in the specified location. We'll use these dependencies later when we build using `cmake`.

## Build Using `cmake`

## Sanity Checks

Assuming the builds succeed, two sanity checks are (1) to compare the speed optimizations in our binary to the latest release, and (2) to make sure `readline` is linked and working properly.