# How to Publish Locally

For local development, when you change `processors`, it is sufficient to publish the changed version locally, on your machine, with this command:

    sbt publish-local

# How to Publish to the Central Server

**Note**: This instructions are for repository administrators only.

For public releases outside of our group, remote publishing is required. For remote publishing, please follow the instructions from this page: http://www.scala-sbt.org/release/docs/Using-Sonatype.html. These instructions work well, with a few observations:

* You first need to create a Sonatype account, step 1 in this page: http://wickedsource.org/2013/09/23/releasing-your-project-to-maven-central-guide/.
* Install the `sbt-pgp` plugin. The page is not very clear about it. We need it. Install following the simple instructions here: http://www.scala-sbt.org/sbt-pgp/. 
* Follow the instructions in [the page above](http://www.scala-sbt.org/release/docs/Using-Sonatype.html) to: 
  * Create and publish PGP keys (if you don't have them already);
  * Modify the `build.sbt` file. The `build.sbt` file in `processors` is already valid (you can use it as example for other projects!);
  * Add your Sonatype credentials (from the account you created previously) to a central place on your machine, e.g., `~/.sbt/0.13/sonatype.sbt`. 
* Finally, to publish use this command: `sbt publishSigned`.
* If this is a snapshot release (i.e., the version number contains `SNAPSHOT`, then you are done. Otherwise, you have to go to  https://oss.sonatype.org/ (click on the `Staging Repositories` menu in the left menu bar) to "close", then "release" your project. This sends your release from the Sonatype server to Maven Central. See this page for more details: http://central.sonatype.org/pages/releasing-the-deployment.html. 



