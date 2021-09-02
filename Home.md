
# About

[Please visit the repository home page.](https://github.com/dstults/teachersFirst)

# Installation

- [Bare Metal](../../wiki/Installation,-Bare-Metal)
- [Cloud](../../wiki/Installation,-Cloud)
- [Docker](../../wiki/Installation,-Docker)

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
