# Contents:

If you are using Jenkins, here are two scripts to help out:

- Sample Jenkinsfile
- Sample deploy.sh script

## Sample Jenkinsfile Groovy config(see actual file in repo for most updated version):
```
pipeline {
	agent any
	tools { 
		maven 'maven-3.8.2'
		jdk 'jdk11'
	}
	stages {
		/*
		stage ('Debug') {
			steps {
				//sh 'printenv';
				//sh 'echo "Working Directory = ${PWD}"'
				//sh 'echo "PATH = ${PATH}"'
				//sh 'echo "M2_HOME = ${M2_HOME}"'
			}
		}
		*/
		stage ("Build") {
			steps {
				echo 'Starting application build...';
                sh 'mvn -B -DskipTests clean package';
				echo 'Build completed!';
			}
		}	
		stage ("Test") {
			steps {
				echo 'Starting application test...';
				sh 'mvn test';
				echo 'Testing completed (although not really)!';
			}
		}	
		stage ("Deploy") {
			steps {
				echo 'Starting application deployment...';
				sh '../deploy.sh ' + env.GIT_BRANCH;
				echo 'Deployment completed!';
			}
		}	
	}
}
```

## Sample script for use during Jenkins deploy stage:
```
#!/bin/bash
if [ $1 = "main" ]; then
    $path = "funteachers.org"
elif [ $1 = "dev" ]; then
    $path = "demo.funteachers.org"
else
    echo ERROR: Unknown branch [ $1 ], aborting!
    exit 1
fi

echo SCRIPT: Deploying branch [ $1 ] to [ $path ] ...
#ssh ubuntu@$path -i ./cloud.pem systemctl stop tomcat9.service    # restart when finished is enough
#scp ubuntu@$path:/var/some_service/events -i ../cloud.pem ./logs/  # get logs
scp -i ../cloud.pem $PWD/target/ROOT.war ubuntu@$path:/tmp
ssh -i ../cloud.pem ubuntu@$path sudo mv /tmp/ROOT.war /var/lib/tomcat9/webapps/ROOT.war
ssh -i ../cloud.pem ubuntu@$path sudo systemctl restart tomcat9.service
echo SCRIPT: Deployment complete!
```