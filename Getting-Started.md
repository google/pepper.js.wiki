## Installing

Clone this repo using [git](http://git-scm.com/downloads).

    git clone git@github.com:google/pepper.js.git

Install the [NaCl
SDK](https://developers.google.com/native-client/sdk/download). Set the
`NACL_SDK_ROOT` environment variable to be an *absolute* path that
points to the desired `pepper_*` directory inside of the NaCl SDK. For
example, to temporarily set the environment variable:

    set NACL_SDK_ROOT=c:\path\to\nacl_sdk\pepper_31  (Windows)
    export NACL_SDK_ROOT=/path/to/nacl_sdk/pepper_31  (Almost everything else)

`pepper_31` and up are supported. (The main dependency on `pepper_31` is
its toolchain, however, and not its header files and libraries. It is
possible to use an older version of Pepper by setting the `LLVM`
environment variable to point to a toolchain other than the one
contained in `NACL_SDK_ROOT`.)

Inside the pepper.js repo, run:

    git submodule update --init

This will clone Emscripten. Install Emscripten's dependencies on your
system:

-   [nodejjs](http://nodejs.org/download/) 0.8 or above
-   [Python](http://www.python.org/download/) 2.7
-   [Java](http://java.com/en/download/index.jsp)
-   Optional: [Clang and LLVM](http://llvm.org/releases/download.html)

On Ubuntu, you can run the following commands to install the
dependencies:

    sudo apt-get install nodejs
    sudo apt-get install python27

Note, however, that Ubuntu Precise does not have a new enough version of
node.js so you will need to build it from source. If you get the
following error while running Emscripten, your version of node.js is too
old:

    TypeError: Object #<Object> has no method 'appendFileSync'

Emscripten expects a `python2` binary to exist. If it does not exist on
your system, such as on OSX, you can create a symlink.
`sudo ln -s /usr/bin/python /usr/bin/python2`

### Note: Clang

Emscripten uses Clang to compile source code into bitcode. This means
Clang is normally a dependency of Emscripten. The build system in the
pepper.js repo is, however, configured to use the PNaCl toolchain
instead of a standard version of Clang. PNaCl is essentially a modified
version of Clang. This is done for two reasons. First, it eliminates an
install-time dependency. Second, Clang was historically not supported on
Windows (but this is beginning to change).

There appear to be a few issues with using the PNaCl toolchain in
Emscripten, such as exception support, but they are being worked on. If
you want to use another version of Clang when compiling the examples,
simply set the `LLVM` environment variable to point to it before
invoking `make`. Similarly, if you want to use the PNaCl toolchain when
using Emscripten in other situations, either set the `LLVM` environment
variable or edit `~/.emscripten`.

If you want to use a version of Clang other than PNaCl on Mac OSX, note
that Emscripten doesn't appear to be entirely happy with Xcode's command
line tools. Downloading prebuilt binaries from LLVM's website or
building them from source are the best options.

## Building the Examples

    cd examples
    make TOOLCHAIN=emscripten CONFIG=Debug
    make TOOLCHAIN=emscripten CONFIG=Release
    make TOOLCHAIN=newlib CONFIG=Debug
    make TOOLCHAIN=newlib CONFIG=Release
    make TOOLCHAIN=pnacl CONFIG=Debug
    make TOOLCHAIN=pnacl CONFIG=Release

When you run Emscripten for the first time, it will build a few
dependencies in the background and the compilation may appear to hang.
Emscripten will also create a create a configuration file named
`~/.emscripten`. You may need to edit this file if it fails to guess the
correct paths, or you want to use a version other than the one it
guessed.

## Running the Examples

    cd .. (out of the examples directory)
    python ./tools/httpd.py

Surf to <http://127.0.0.1:5103/examples/examples.html>. Note that this
web server can be accessed remotely, for better and for worse.

Note that to run the NaCl examples you'll need to pass `--enable-nacl`
to Chrome on the command line or enable it in `about:flags`.
