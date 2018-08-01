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

Before running the commands below:
* Make sure that you use `sbt` version `1.1.x`. sbt version `0.x` doesn't work.
* Open `../contrib/swig/build.sbt`, and add the `javaOptions` line discussed in [this issue](https://github.com/clab/dynet/issues/1416). 

`cmake .. -DEIGEN3_INCLUDE_DIR=/usr/local/include/eigen3/ -DENABLE_CPP_EXAMPLES=ON -DENABLE_SWIG=ON`

Make sure that the current directory (`build/`) contains a `Makefile` now.

`make -j 4`

Change `4` in the command above to the number of cores on your machine. The 13'' MacBook Pro, for example, has 2 cores.

### Check that the compilation succeeded:

`cd contrib/swig`

You should have 3 jar files in this directory. Then run this command in the same directory:

`scala -cp dynet_swigJNI.jar:dynet_swigJNI_dylib.jar:dynet_swigJNI_scala_2.11.jar:target/scala-2.11/classes/ edu.cmu.dynet.examples.XorScala`

You should see some output ending with these lines:
```
...
iter = 27, loss = 1.8207658E-13
iter = 28, loss = 5.77316E-14
iter = 29, loss = 1.15463195E-14
```

## On Linux (Ubuntu)

### Required tools

You may not have pre-installed all the tools required for the procedure.  Depending on the completeness of the installation, the possible missing pieces are "essential build tools," `hg` (mercurial), `cmake`, `git`, `swig`, `java`, `sbt`, and `scala`.  Whether or not these are already installed can often be tested with the `which` command.

* "Essential build tools" are unnamed utility programs that yet other programs expect to have already been installed.  To avoid surprises, double check:<br>
```sudo apt-get install build-essential```
* `hg` (mercurial) is used only to fetch the source code to the *eigen* vector library which *dynet* depends on.<br>
```sudo apt-get install mercurial```
* `cmake` is used by *dynet* to build its Makefile.<br>
```sudo apt-get install cmake```
* `git` is used to fetch the source code for *dynet*.<br>
```sudo apt-get install git-core```
* `swig` eventually creates the `scala` interface for *dynet*.
```sudo apt-get install swig```
* `java` is used both by `sbt` and `scala`.<br>
```sudo apt-get install default-jdk```






TODO

## On Windows