**TODO** _Will describe a way to use a skinny war to overlay on the geozet viewer war to make a customized version to suit your deployment_

## requirements
* basic [Maven](http://maven.apache.org/users/index.html) knowledge
* 

## procedure
### create your war project
Create a new Maven project with a packaging type "war" either using the commandline or a text editor.

### add dependencies
You need to add a dependency on the geozetviewer war artifact of your project

	<dependency>
		<groupId>nl.geozet</groupId>
		<artifactId>geozet-webapp</artifactId>
		<packaging>war</packaging>
		<version>1.1</version>
	</dependency>

You may also need to add the geozet repository to your project so that Maven can find it.

	<repository>
		<id>github</id>
		<name>geozet releases repository</name>
		<url>https://github.com/geozet/geozet-maven-repo/raw/master/releases</url>
		<snapshots>
			<enabled>false</enabled>
		</snapshots>
	</repository>

### customize war plugin
Your pom.xml should already have the ```maven-war-plugin``` defined, this now needs some configuration options.

    	<plugin>
		<groupId>org.apache.maven.plugins</groupId>
		<artifactId>maven-war-plugin</artifactId>
		<version>2.1.1</version>
		<configuration>
	...
		</configuration>
	</plugin>

### run a build
Use the Maven command to create a build, this is mostly to see if things are working properly before you start modifying.
```mvn install``` should give you a repackaged .war file ```mvn jetty:run```should fire up the [Jetty](http://jetty.codehaus.org/jetty/) servlet container for you to [point your browser at](http://localhost:8020/).

## Make your modifications

