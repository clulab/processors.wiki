Computer files are like household windows: after you open them, you have to close them.  You can’t just forget and you can’t get interrupted indefinitely and not get around to it.  Doors, drawbridges, graphic contexts, and network sockets work similarly.  Let’s call them all resources and what you do is release them.  That might not happen if you either a) forget to program the release() or b) the release code never gets called because the program gets interrupted by an exception and never gets around to it<sup>[*](details)</sup>.  Lucky for us, there are good ways of handling these issues.  Unfortunately, the number of ways to do this in Scala has sometimes been close to zero and at other times two or more.  This page describes the currently favored way to release resources in CLU Lab Scala code (and what to do if that’s not an option).

You’d think it shouldn’t be a big deal.  Other (temporarily) more popular languages have standard techniques for the situation.  [Java code](https://docs.oracle.com/javase/tutorial/essential/exceptions/tryResourceClose.html) generally looks like
```java
import java.io.FileNotFoundException;
import java.io.PrintWriter;

public class JavaUsingExample {

    void sayHello() throws FileNotFoundException {
        try (PrintWriter printWriter = new PrintWriter("hello.txt")) {
            printWriter.println("Hello, World!");
        }
    }
}
```
and [Python code](https://realpython.com/python-with-statement/) like
```python
with open("hello.txt", mode="w") as file:
    file.write("Hello, World!")
```
Java includes explicit, in-your-face, checked exceptions that alerts the programmer of possible adverse conditions.  In this example, they are simply forwarded to the caller.  In Scala, the same exceptions can be thrown and forwarded, but it happens behind our backs, sometimes without the programmer’s awareness.  That makes it is easy to overlook the possibility of an explicit close() being missed in Scala.

Unfortunately, Scala versions 2.11 and 2.12, which were the rage when much of processors was first written, did not come pre-supplied with a constructs like these.  As a result, close() has often been called manually (when not forgotten), possibly without a proper try/(catch/)finally construct, or we’ve written library code ([Closer](https://github.com/clulab/processors/blob/master/main/src/main/scala/org/clulab/utils/Closer.scala), [TryWithResources](https://github.com/lum-ai/common/blob/master/src/main/scala/ai/lum/common/TryWithResources.scala) to handle it.

Starting with Scala 2.13, a standard implementation, [Using](https://scala-lang.org/files/archive/api/2.13.x/scala/util/Using$.html), is included in the Scala library.  Even better, this implementation has been backported to Scala 2.11 and 2.12 in a [compatability library](https://github.com/scala/scala-collection-compat) that is now included in processors via a dependency configured in [build.sbt](https://github.com/clulab/processors/blob/master/main/build.sbt):
```
"org.scala-lang.modules"     %% "scala-collection-compat"  % version
```
This renders our our custom libraries obsolete and their use is being discouraged if not deprecated.

