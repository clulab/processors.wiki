## Introduction

CLU Lab projects tend to involve **lots** of information that isn't source code.  Often this is just the "big" and "data" from Big Data that includes corpora, neural network models, and word embeddings where lots indicates size.  However, it can also mean many smaller pieces like grammar rules, stop word lists, ontologies, configuration files, and the like where lots refers to the count.  Either way, and perhaps because of the wide range, managing this data is often not as straightforward as managing the code that uses it.  There are many choices to be made, quirks to be aware of, gotchas to avoid, formats to use, standards to meet, code to share, etc.  While advice abounds on the internet, it might not be obvious how it relates to local practices, so that is the emphasis of this work in progress.  Here's what you *might* need to be aware of when working with data.

## Access
In the end, almost all the data we work with will end up in a file/document on the local disk.  Occasionally information is retrieved on the fly from a network, but that is not addressed here.  In part because we very often use Java/Scala, there is a distinction made between accessing the data as a file and accessing it as a resource.  It may be the very same data in each case, but the procedure for getting to it is different.

* Files

Files are less dependent on programming language, closely related to the operating system, and generally more flexible.  They can be erased, moved, copied, and read with random access.  Interfaces are provided through classes including `File` in `java.io` and `Path` and `Files` in `java.nio.file`.  There are lots of tutorials about them such as [Basic I/O](https://docs.oracle.com/javase/tutorial/essential/io/index.html).  Something very important to remember is that finding a file is often dependent on the current (or present) working directory.  If you try to access a file and get `null` returned or an exception thrown and especially if you use a relative path (such as either `file.txt` or `./file.txt`), it may be that the development environment is manipulating the working directory in ways not obvious to you.  It may be helpful to check where `.` is with code such as
```scala
println(new java.io.File(".").getAbsolutePath)
```

Something else to remember is that Java/Scala does not interpret `~` as your home directory.  To get that try
```scala
System.getProperty("user.home")
```
and build a file name from there.

Some calls that access files, most often executables, make use of the operating system's `$PATH` environment variable and it is sometimes help to double check its value:
```scala
println(System.getenv("PATH").split(java.io.File.pathSeparator).mkString("\n"))
```

* Resources

Resources on the other hand, are more specific to Java/Scala, look more like URLs, and are meant to be read only via a stream interface.  They wouldn't generally be moved around, have names unknown at program build time, or even go missing.  If you have the `jar` file that is running your code, the resources should be right there in the same `jar` file with it or in a different `jar` or `zip` file close by that is providing library-like support of the main program.  Your development tools should see to it that the resource is packaged in the `jar`, possibly by copying it from a file somewhere in the build environment.  The interface to resources is provided by methods in `ClassLoader`, which knows about how the program was started up and where classes and resources can be found.  There are several ways to get ahold of a class loader and create a resource stream for reading the data:
```scala
this.getClass.getResourceAsStream("/resource.txt" )
this.getClass.getClassLoader.getResourceAsStream("/resource.txt")
Thread.currentThread.getContextClassLoader.getResourceAsStream("/resource.txt")
```
The semantics of these variations differ in how relative paths are treated and there can be differences between the result of `getClassLoader` and `getContextClassLoader`, apparently.  Sometimes problems can be diagnosed by checking where the class loader thinks it is operating, more or less its working directory:
```scala
println(this.getClass.getResource("."))
```

Similarly to how file access is influenced by `$PATH`, resource access is influenced by a "classpath", either one specified in the `$CLASSPATH` environment variable, one added in the command line call to `java` with `-cp` or `-classpath`, by an IDE run configuration, etc.  For class loaders that are instances of `URLClassLoader`, which is often the case, one can check where all resources are expected to possibly reside with
```scala
Some(this.getClass.getClassLoader.asInstanceOf[java.net.URLClassLoader])
    .foreach(_.getURLs.foreach(println))
```

`Jar` files are largely compatible with `zip` files, so one can usually change the file's extension to `.zip` and look inside the file for the resource in question.

## Path
* Absolute
* Relative

## Contents
* Data
* Objects

## ClassLoader
* Thread
* ClassProvider

## Environment
* IntelliJ
* sbt

## Programming Language
* Scala
* Java

## Closing
* Manual
* Automatic

## Encoding
* utf-8
* 8851

## Incorporation into Project
* /src/main/resources
* libraryDependencies

## Slashes
* Forward slash
* Backslash

## Libraries
* processors
* eidos
* dynet

## Size
* Small
* Medium
* Large

## Examples
* Glove
* Properties
* Rules
* Models
* Config
* logback.xml
* yaml


