## Running locally
After checking out the source code you can use the preconfigured Jetty instance to run the webapplication using Maven, open your command prompt, cd to the geozet-webapp\ directory and do: `mvn jetty:run`. 
This preconfigured Jetty server runs at [http://localhost:8020/geozetviewer](http://localhost:8020/geozetviewer)

Another way is to drop the .war file created by running `mvn package` in your local Tomcat installation.

## "In the wild" deployments
Some versions and adaptations can be seen running at the following locations:

* https://geozet.koop.overheid.nl/overuwbuurt/overheidnl/
