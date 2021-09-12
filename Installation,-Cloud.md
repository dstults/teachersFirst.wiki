# (WIP)

Follow directions for Bare Metal installation first.

### Important directories:
- /etc/tomcat9  (and by extension...) /etc/tomcat9/Catalina/
- /var/lib/tomcat9/webapps
- /var/log/tomcat9

Sample EFS-enabled cloud installation script:
```
#!/bin/bash
echo === Running apt update & upgrade...
apt update -y
apt upgrade -y

echo === Installing Apache Tomcat and built-in manager...
apt install tomcat9 tomcat9-admin tomcat9-docs

# Once you've set up your EFS with all the needed files, you can uncomment these:

#echo === Copying over user configuration (for manager access)
#cp /var/efs/scripts/tomcat-users.xml /etc/tomcat9

#echo === Replacing the Tomcat ROOT application... 
#rm -rf /var/lib/tomcat9/webapps/ROOT
#cp -r /var/efs/war/ROOT /var/lib/tomcat9/webapps

#echo === Configuring the systemd sandbox...
#cp /var/efs/scripts/tomcat9.service /lib/systemd/system
#systemctl daemon-reload

# This might be a little heavy-handed:
echo === Updating /var/log file privileges...
chmod -R 777 /var/log

echo === Restarting Tomcat
systemctl restart tomcat9.service

echo .
echo You can access the Tomcat Manager at 'http://<yoursite>:8080/manager/html'
echo (Note: it might be port 80 if you modified that configuration first.)
echo .
```