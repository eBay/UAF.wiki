# BuildingAndRunningUAFServerUsingMaven
This was my first use of Maven; but barring some errors, I was able to deploy the server.
So it must be easy to set up and get it running.

## Prerequisite

Make sure that the following are installed:
* Java
* Maven
* Tomcat

## Get Code
One can fork and clone the repo or download the code from <https://github.com/eBay/UAF>.

## Building the projects

###  "fido-uaf-core"
Building this project is important as the "fidouaf" project is dependent on it.
To build it:
cd to the "fido-uaf-core" dir path;
and run the command 
```
mvn compile
```

There might be some errors that occur depending on your Java version or the plugins mentioned in the files.
I got some too. If someone gets an error and needs help, let me know. I'll try to help.

Once done, if successful, you should see something similar to the following on the console
```
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time: 1.784s
[INFO] Finished at: Fri Apr 01 20:47:05 KST 2016
[INFO] Final Memory: 11M/171M
[INFO] ------------------------------------------------------------------------
```

### "fidouaf"
Once "fido-uaf-core" is built; we can now build "fidouaf"
To build it:
cd to the "fidouaf" dir path
Run the following command
```
mvn compile
```
Once done; you should see a success message similar to the one above.

After that it needs to be packaged for deployment. Run the following command:
```
mvn package
```
Once done you will see the below directory created in your path
```
./target/fidouaf-0.0.1-SNAPSHOT/WEB-INF/
```
This is the directory to deploy on the local server.

## Deployment and testing
Now you can deploy the code on the Tomcat server as a webapp.
To get help for deployment, you can use this [link](http://www.puschitz.com/InstallingTomcat.html).

If successful, you should be able to test it with the following links:
[http://localhost:8080/fidouaf/v1/history](http://localhost:8080/fidouaf/v1/history)

You should get the empty JSON list as a response:
```
[]
```

## Bravo!!
Your UAF server is now successfully deployed.