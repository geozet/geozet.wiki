**TODO** _Will describe a way to use a skinny war to overlay on the geozet viewer war to make a customized version to suit your deployment_

## requirements
* A working installation of [Maven](http://maven.apache.org) and [basic](http://maven.apache.org/users/index.html) knowledge on using it 

## procedure
### create your war project
Create a new Maven project with a packaging type "war" either using the commandline or a text editor.

	mvn archetype:generate

Choose the `maven-archetype-webapp` artifact type from the list that you get, next answer the questions for the `groupId`, `artifactId` and `version`. This procedure is detailed at: [Maven Archetype Plugin > Usage](http://maven.apache.org/archetype/maven-archetype-plugin/usage.html)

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
Your pom.xml should already have the `maven-war-plugin` defined, this now needs some more configuration options.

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
`mvn install` should give you a repackaged .war file in the target directory.

### deploy a build
Maven will let you deploy the build on a local servlet container, my favorite is Jetty. To get this working you need to add the `maven-jetty-plugin` to the build section of your `pom.xml`:

	<plugin>
		<groupId>org.mortbay.jetty</groupId>
		<artifactId>maven-jetty-plugin</artifactId>
		<version>6.1.26</version>
		<configuration>
			<scanIntervalSeconds>3</scanIntervalSeconds>
			<stopKey>jetty-stop</stopKey>
			<stopPort>9999</stopPort>
			<connectors>
				<connector implementation="org.mortbay.jetty.nio.SelectChannelConnector">
					<port>8020</port>
					<maxIdleTime>60000</maxIdleTime>
				</connector>
			</connectors>
			<webAppConfig implementation="org.mortbay.jetty.plugin.Jetty6PluginWebAppContext">
				<sessionHandler implementation="org.mortbay.jetty.servlet.SessionHandler">
					<sessionManager implementation="org.mortbay.jetty.servlet.HashSessionManager">
						<usingCookies>false</usingCookies>
					</sessionManager>
				</sessionHandler>
			</webAppConfig>
	</configuration>
	</plugin>

This will then let you run `mvn jetty:run` to fire up the [Jetty](http://jetty.codehaus.org/jetty/) servlet container for you to [point your browser at](http://localhost:8020/).

## Make your modifications
Up until now we have just wrapped the geozet-webapp inside a new `.war` file, next we can start our modifications.

### unzip
### pick
### edit
### build