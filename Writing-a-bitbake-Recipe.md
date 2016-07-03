bitbake is the package build technology used in OpenEmbedded/Yocto.

A bitbake recipe `hello-cross-compilation_1.0.bb` could simply look like:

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

The folder structure could be (using https://github.com/FrankBau/meta-marsboard-bsp as the Yocto layer)

    meta-marsboard-bsp/
    ├── recipes-app
    │   ├── hello-cross-compilation
    │   │   ├── hello-cross-compilation
    │   │   │   ├── autogen.sh
    │   │   │   ├── configure.ac
    │   │   │   ├── COPYING
    │   │   │   ├── Makefile.am
    │   │   │   ├── README.md
    │   │   │   └── src
    │   │   │       ├── hello.c
    │   │   │       └── Makefile.am
    │   │   ├── hello-cross-compilation_1.0.bb




Note that, for simplicity, all source files are included in the recipe. Usually not the files but an URI to a repository containing the sources is specified:

  