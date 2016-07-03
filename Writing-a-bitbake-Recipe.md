bitbake is the package build technology used in OpenEmbedded/Yocto.

A bitbake recipe could simply look like:

    DESCRIPTION = "hello"
    SECTION = "examples"
    DEPENDS = "opencv"
    LICENSE = "MIT"
    LIC_FILES_CHKSUM = "file://COPYING;md5=121076f22426f071132beb530878a672"

    SRC_URI = "file://src/Makefile.am \
               file://src/bop.cpp \
               file://Makefile.am \
               file://COPYING \           
               file://README.md \
               file://configure.ac \
               file://autogen.sh \
              "

    S = "${WORKDIR}"

    inherit autotools pkgconfig
