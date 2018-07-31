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

If the above command fails, please:
* Make sure that you use `sbt` version `1.1.x`. I tried version `0.x`, and it doesn't work.
* Take a look at [this issue](https://github.com/clab/dynet/issues/1416). It is likely that the fix suggested (adding `javaOptions` to `build.sbt`) will resolve this failure.

### Check that the compilation succeeded:

`cd contrib/swig`

You should have 3 jar files in this directory. Then run this command in this directory:

`scala -cp dynet_swigJNI.jar:dynet_swigJNI_dylib.jar:dynet_swigJNI_scala_2.11.jar:target/scala-2.11/classes/ edu.cmu.dynet.examples.XorScala`

You should see some output ending with these lines:
```
...
iter = 27, loss = 1.8207658E-13
iter = 28, loss = 5.77316E-14
iter = 29, loss = 1.15463195E-14
```

## On Linux

TODO