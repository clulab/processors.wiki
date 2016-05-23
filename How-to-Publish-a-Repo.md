### How to Publish a Repository

## Sonatype account
First, make sure you have an account setup with Sonatype, which manages the publishing process. Read this for details: https://maven.apache.org/guides/mini/guide-central-repository-upload.html 

## Publish to the Sonatype server
* Make sure the version numbers match the version you plan to release in `build.sbt`, `CHANGES`, `README`.
* `git tag` to create a tag with this version number.
* Type `sbt publishSigned` in the project you plan to release to upload it to the Sonatype server.

## Close/Release the project at Sonatype
* Go to https://oss.sonatype.org/index.html#stagingRepositories and login with the account you created in the first step. 
* After login you should see a page that looks like this: ![Sonatype](http://surdeanu.info/mihai/sonatype.png)

## Advance the version number of the project
Advance the version number of the project, e.g., if you just released `5.8.1` the next version should be `5.8.2-SNAPSHOT`. Commit and push the new number.

