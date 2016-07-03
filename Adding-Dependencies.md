Let's say your program requires [OpenCV](http://opencv.org/). 

in `configure.ac` add a line

    PKG_CHECK_MODULES([OPENCV],[opencv])

and in the src/Makefile.am add two lines

    AM_CPPFLAGS = $(OPENCV_CFLAGS)
    hello_LDADD = $(OPENCV_LIBS)
