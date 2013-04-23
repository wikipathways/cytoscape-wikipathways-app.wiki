Before adding a dependency make sure that it is not available in a [Maven repository](http://search.maven.org/) that could be accessed directly. 

1. Copy local jar into local repository directory<br>
`cp dependency.jar cytoscape-wikipathways-app/localRepo/`

2. Add line in localsetup.sh file to install dependency locally<br>
`mvn install:install-file -Dfile={path-to-app-directory}/cytoscape-wikipathways-app/localRepo/dependency.jar`<br>Then run the local setup script.<br>
`./localsetup.sh`

3. Open the pom.xml file to define the new dependency (cytoscape-wikipathways-app/wikipathways.app/pom.xml)

4. Add new dependency in pom.xml file (within the dependencies tag) - groupId = org.pathvisio, artifactId = pathvisio-core, optional has to be true!<br>
```xml
<dependency>
    <groupId>prefix</groupId>
    <artifactId>jar-name</artifactId>
    <version>version</version>
    <optional>true</optional>
</dependency>
```

5. Add dependency to Maven shading plugin to make sure it is included in the resulting jar (search for maven-shade-plugin) - add include line to existing configuration artifact set.<br>
```xml
<configuration>
    <artifactSet>
       <includes>
          **<include>prefix:jar-name</include>**
       </includes>
    </artifactSet>
</configuration>
```


1) add jar in localRepo

2) add one line in localsetup.sh (compare to org.pathvisio.core.jar as an example) and run localsetup.sh

3) go to wikipathways.app/pom.xml

4) add dependency under dependencies (again use org.pathvisio:pathvisio-core) as an example

5) add artifact in plugin: maven-shade-plugin - in configuration

6) run mvn install and see if the jar gets included