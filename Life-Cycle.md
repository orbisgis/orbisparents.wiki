The project life cycles are managed by GitHub actions using 3 scripts :

 - `Build CI` : compile the project, run the tests, build the javadoc and check that the changelog has been updated if a source file has been edited. It is used as a check for the pull request validation.
 - `Snapshot CI` : compile the project and deploy it on Sonatype Nexus.
 - `Release CI` : make the project release, move to next iteration, deploy on Sonatype Nexus and create a dedicated branch for the old version and create the GitHub release.