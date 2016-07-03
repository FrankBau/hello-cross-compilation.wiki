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

Using <https://github.com/FrankBau/meta-marsboard-bsp> as the Yocto layer, the folder structure could be

    meta-marsboard-bsp/
    ├── recipes-app
    │   ├── hello-cross-compilation
    │   │   ├── hello-cross-compilation_1.0.bb
    │   │   ├── hello-cross-compilation
    │   │   │   ├── autogen.sh
    │   │   │   ├── configure.ac
    │   │   │   ├── COPYING
    │   │   │   ├── Makefile.am
    │   │   │   ├── README.md
    │   │   │   └── src
    │   │   │       ├── hello.c
    │   │   │       └── Makefile.am
 




Note that, for simplicity, all source files are included in the recipe. Usually not the files but an URI to a repository containing the sources is specified. Replace the `SRC_URI` block by the following lines to achieve this:

    SRCREV = "1139e56e70acac646dbecdbe36c46586e79aceb3"
    SRC_URI = "git://github.com/FrankBau/hello-cross-compilation.git"

    S = "${WORKDIR}/git"

Note, that the git fetcher will place the source files in a subfolder git, which is also specified in the last line.