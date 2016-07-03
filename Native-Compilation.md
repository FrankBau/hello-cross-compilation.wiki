Clone the git repo using 

    git clone https://github.com/FrankBau/hello-cross-compilation.git

on your machine.

Open a shell (bash), navigate to the `hello-cross-compilation` folder and enter:

    ./autogen.sh
    ./configure 
    make

For a real-world project, the last step is often a system wide installation which is omitted for this toy project:

    sudo make install
