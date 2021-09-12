TODO: Finish this

# Linux Instructions

1. Install MariaDB and Tomcat 9 on your favorite Linux distro.
```
sudo apt install mariadb-server tomcat9 tomcat9-admin tomcat9-docs
```

2. To set up SQL database, run this command to set the password and to make it more secure:
```
sudo mysql_secure_installation
```
Next add the following section to your ```/etc/tomcat9/tomcat_users.xml``` to set up accounts for the manager:
```
...
```

3. (optional but highly recommended) Set up the Apache Tomcat manager for easy updates to your app. The official instructions are nightmare sauce. I will give better instructions at a later date. I have offered a better unofficial guide below the official one.
- https://tomcat.apache.org/tomcat-7.0-doc/manager-howto.html
- https://www.baeldung.com/tomcat-manager-app
( Note, when connecting to your manager, the link will look something like this: ```http(s)://(yourserver)/manager/html``` )

4. Download the latest release here (the "ROOT.war" file) and install to your Tomcat webapps directory:
- https://github.com/dstults/teachersFirst/releases

5. Modify this json file to your liking, save as config.json, and place in [path]:
```
{
ALL YOUR CONFIGS
}
```

## Troubleshooting:
- Make sure your ports are being forwarded to the outside world