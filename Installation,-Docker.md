
# Instructions

This is my preferred method.

0. If you're building for 32-bit ARM, there are no official Tomcat releases, just build up from a raw Ubuntu base and install Tomcat and OpenJDK 11.

1. Share data folders xyz...

2. Publish ports xyz...

3. The script(s) should look like ...

4. Place config file in ...

5. Run the database container and then run the tomcat container.


# Sample Scripts and Configs

## Dockerfiles

### MariaDB
```
# TODO
```

### Vanilla Hub Tomcat
```
# TODO
```

### Custom Ubuntu Build
```
RUN apt update && \
	apt upgrade -y && \
	apt install -y net-tools iputils-ping curl && \
	apt install -y tomcat9 tomcat9-admin tomcat9-docs

# DOUBLE-CHECK: Shouldn't need this because the tomcat9 should install it as a dependency
#	apt install openjdk-11-jre openjdk-11-jre-headless -y && \

RUN ln -s /etc/tomcat9 /usr/share/tomcat9/conf && \
	mkdir /usr/share/tomcat9/temp

WORKDIR /usr/share/tomcat9
CMD ["/usr/share/tomcat9/bin/catalina.sh","run"]
COPY ./conf /etc/tomcat9/
COPY ./ServerInfo.properties /usr/share/tomcat9/lib/org/apache/catalina/util/ServerInfo.properties
```

## Sample CLI Launch Script:

```
# TODO
```
