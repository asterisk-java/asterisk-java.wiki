These links were useful when setting up to deploy to maven central
* http://central.sonatype.org/pages/ossrh-guide.html
* http://central.sonatype.org/pages/apache-maven.html
* http://intohand.com/blog/post/how-to-publish-your-open-source-library-to-maven-central

This command will push a build to the staging repository
* mvn clean deploy -P release

The staging repository is located at https://oss.sonatype.org/#stagingRepositories

