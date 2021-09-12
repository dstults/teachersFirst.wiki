# How to fix some common errors:

## Reference to an app's context.xml that doesn't exist?

It might be referring to /etc/tomcat9/Catalina/localhost/{app_in_question}.xml

## Purging Tomcat before Reinstalling

I usually forget the share folder. Keeping it while deleting everything else gets you confusing errors after you reinstall and (fail to) run Tomcat. Internet searches will actively mislead you.

```
sudo apt remove --purge tomcat9
sudo rm -rf /etc/tomcat9
sudo rm -rf /var/lib/tomcat9
sudo rm -rf /var/log/tomcat9
sudo rm -rf /usr/share/tomcat9
```
