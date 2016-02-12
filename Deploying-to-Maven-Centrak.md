These links were useful when setting up to deploy to maven central
* http://central.sonatype.org/pages/ossrh-guide.html
* http://central.sonatype.org/pages/apache-maven.html
* http://intohand.com/blog/post/how-to-publish-your-open-source-library-to-maven-central

This command will push a build to the staging repository
* mvn clean deploy -P release

The staging repository is located at https://oss.sonatype.org/#stagingRepositories

It is also necessary to add these entries to your maven settings.xml

    <servers>  
        <server>                                                                                                                                                                                                                                               
            <id>ossrh</id>                                                                                                                                                                                                                                   
            <username>username</username>                                                                                                                                                                                                                   
            <password>password</password>                                                                                                                                                                                                                    
        </server>                                                                                                                                                                                                                                          
                                                                                                                                                                                                                                                       
                                                                                                                                                                                                                                                       
    </servers>                                                                                                                                                                                                                                     
  <profiles>                                                                                                                                                                                                                                     
                                                                                                                                                                                                                                                       
    <profile>                                                                                                                                                                                                                                          
      <id>ossrh</id>                                                                                                                                                                                                                                   
      <activation>                                                                                                                                                                                                                                     
        <activeByDefault>true</activeByDefault>                                                                                                                                                                                                        
      </activation>                                                                                                                                                                                                                                    
      <properties>
        <gpg.executable>gpg2</gpg.executable>
        <gpg.passphrase>pass-phrase</gpg.passphrase>
        <gpg.keyname>key name</gpg.keyname>
      </properties>
    </profile>
`