# How to fix some common errors:

## How to check if it's actually listening or what port it's listening on?

```sudo netstat -ltnp```
- -l = Listening
- -t = TCP
- -n = show Numbers
- -p = program name (needs sudo)

You're specifically looking for the program "Java" running on any of ports 80, 8080, 443 and/or 8443.

You might need to install ```net-tools```.

## Reference to an app's context.xml that doesn't exist?

It might be referring to /etc/tomcat9/Catalina/localhost/{app_in_question}.xml

## Purging Tomcat before Reinstalling

Tomcat does not like being purged, if you miss anything, it will break on launch with any of a variety of unclear reasons.

Internet searches will actively mislead you on the causes.

```
sudo apt remove -y --purge tomcat9 tomcat9-admin tomcat9-common tomcat9-docs
sudo rm -rf /etc/tomcat9
sudo rm -rf /var/lib/tomcat9
sudo rm -rf /var/log/tomcat9
sudo rm -rf /usr/share/tomcat9
```
