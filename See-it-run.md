## Running locally
After checking out the source code you can use the preconfigured Jetty instance to run the webapplication using Maven, open your command prompt, cd to the geozet-webapp\ directory and do: `mvn jetty:run`. 
This preconfigured Jetty server runs at [http://localhost:8020/geozetviewer](http://localhost:8020/geozetviewer)

Another way is to drop the .war file created by running `mvn package` in your local Tomcat installation.

## Automatic builds
Currently there is a [build server](http://gisdemo.agro.nl/jenkins/) running an [automated build of the issue#4 branch](/geozet/geozet/tree/issue%234), this does automatic deploy to: [http://gisdemo.agro.nl/geozetviewer/](http://gisdemo.agro.nl/geozetviewer/). 

## "In the wild" deployments
Some versions and adaptations can be seen running at the following locations:

* http://geodata.nationaalgeoregister.nl/apps/geozetviewer/
* http://nieuwsinkaart.nl/geozetnijmegen/
* http://gisdemo.agro.nl/vpziek/
* http://www.geozet.nl/?p=172
