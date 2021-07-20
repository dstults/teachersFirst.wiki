
# About

See the readme.md on the home page of the project:
- https://github.com/dstults/teachersFirst

# Installation - Hardware/Cloud Deployment

1. Install MariaDB, Java 11 and Tomcat 7 on your favorite Linux distro.

2. To set up SQL database, run this command to set the password and to make it more secure:
```
...
```
Next run this script, replacing xyz with your password:
```
...
```

3. (optional but highly recommended) Set up the Apache Tomcat manager for easy updates to your app. The official instructions are nightmare sauce. I will give better instructions at a later date. I have offered a better unofficial guide below the official one.
- https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html
- https://www.baeldung.com/tomcat-manager-app

4. Download the latest release here:
- https://github.com/dstults/teachersFirst/releases

5. Modify this json file to your liking, save as config.json, and upload to [path]:
```
{
ALL YOUR CONFIGS
}
```

5. Connect to http(s)://(yourserver)/manager/html and input your password to upload the servlet that you just downloaded.

# Containerization

This is my preferred method.

0. If you're building for ARM, there are no official Tomcat7 releases, just build up from a raw Ubuntu base and add Tomcat7 and OpenJDK 10 or 11.

1. Share data folders xyz...

2. Publish ports xyz...

3. The script(s) should look like ...

4. Place config file in ...

5. Run the database container and then run the tomcat container.

# Editing the Source Code:

You'll need an IDE to edit the code and some way of building it when you're ready.

## IDE:
1. Install VS Code

## Building on Windows:
0. Install Chocolatey (all the instructions will assume you did this, though you can Google how to do each step without):
- https://chocolatey.org/install

1. Install OpenJDK 11:
```
??? choco install openjdk11
```

2. Install Maven:
```
??? choco install maven
```

3. Install Nano/Git:
```
??? choco install nano
??? choco install git
```

## Building on Mac:

Process is about the same, just do the Mac equivalents (you should have a much more powerful CLI to begin with for this).
