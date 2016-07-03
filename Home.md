## What is this repository for? ##

This is a simple example used for demonstrationg native and cross-compilation and integration into a bitbake recipe.

### [[Native Compilation]] ###

### [[Cross Compilation]] ###

## [[Adding Dependencies]] ##

Let's say your program requires OpenCV. 

in configure.ac add two lines:

    AC_PROG_CXX
    PKG_CHECK_MODULES([OPENCV],[opencv])

The first line enables the C++ compiler and the second line obviously declares the dependency to OpenCV.

in the src/Makefile.am add two lines:

    AM_CPPFLAGS = $(OPENCV_CFLAGS)
    hello_LDADD = $(OPENCV_LIBS)

## Further Reading ##

"Autotools Mythbuster"; https://autotools.io
