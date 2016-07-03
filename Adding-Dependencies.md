Let's say your project requires [OpenCV](http://opencv.org/) as a dependency.

in `configure.ac` add a line

    PKG_CHECK_MODULES([OPENCV],[opencv])

and in the `src/Makefile.am` add two lines

    AM_CPPFLAGS = $(OPENCV_CFLAGS)
    hello_LDADD = $(OPENCV_LIBS)

which take care of adding the right compiler flags and link libraries for your project. 