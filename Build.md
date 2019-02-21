# Install

Make sure the you download the submodules.

```bash
git clone --recurse-submodules git://github.com/Macaulay2/M2.git MyM2
# OR
git clone git://github.com/Macaulay2/M2.git
cd MyM2
git submodule update --init --recursive
```

For the remainder of the set up, the top-level project directory is `MyM2/M2`.

Create the configure script. Uses autoconf, automake?, autoheader, etc...

```bash
make
```

Since a recent version of `make` is needed, I'm going to stick to `gmake`,
as a recent version of it is easier to get.

Run the configure script with the appropriate compliler. Doesn't take too long.
The `--enable-download` option downloads copies of a number of 3rd-party libraries and programs,
as gziped tarballs from the Macaulay2 website.
The `readline` library option is there, according to the upstream documentation, to fix some bugs.


```bash
./configure CC=/usr/local/bin/gcc-8 CXX=/usr/local/bin/g++-8 --enable-download --enable-build-libraries="readline"
```

Run make to build Macaulay2 and all 3rd-party libraries and programs.

```bash
gmake
gmake check    # optional (1)
gmake install  # optional (2)
```

This takes a long while. Much longer than neccessary.
For example, it downloads and compiles Boost version 1.56,
even though I have properly installed Boost version 1.68.

The first optional command runs the testcases.
However, most are M2 packages' tests (not part of the core system), and they too take forever,
with little to no relevance to the system itself.

The second optional command is not needed, like ever. May be in very rare cases.
If the build is to be used for actual research,
a (packaged) release build is probably a better alternative.
If the build is to be used for development, install is hardly required.

# Development

Once the build succeeds, changes to the core system can be build from within the `Macaulay2`
subdirectory. For example,

```bash
cd Macaulay2
gmake
../usr-dist/x86_64-Darwin-MacOS-10.14.1/bin/M2-binary  # path may vary
```

# Caveats

* I had to add `-I/usr/local/opt/libxml2/include/libxml2/` to the CFLAGS in the Makefiles
  for both `Macaulay2/d` and `Macaulay2/system`.
* All the documentation is generated at the end.
  This includes running all of the Macaulay2 package tests and generating html.
  Takes too long. Check if it's optional.