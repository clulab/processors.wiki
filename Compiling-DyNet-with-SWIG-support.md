# Compiling DyNet with SWIG support

## On Mac OS X

###  Install homebrew, if you don't have it:
`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

### Install necessary tools:
`xcode-select --install`

`brew install cmake hg`

`brew install --HEAD eigen`

`brew install swig`

`brew install sbt@1`

### Clone DyNet:
`git clone https://github.com/clab/dynet.git`

### Compile the C++ DyNet with SWIG support:
`cd dynet/`

`mkdir build`

`cd build/`

`cmake .. -DEIGEN3_INCLUDE_DIR=/usr/local/include/eigen3/ -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON`

Make sure that the current directory (`build/`) contains a `Makefile` now.

`make -j 4`

Change `4` in the command above to the number of cores on your machine. The 13'' MacBook Pro, for example, has 2 cores.

## On Linux

TODO