Here the `Jenkinsfile` is stored in git repo that contains the pipeline script

### Adding Jenkins file
* Create a file with name `Jenkinsfile` without extension
* Add the below code
<pre>
pipeline {
    agent any 
    stages {
        stage('init') { 
            steps {
                bat 'node -v'
            }
        }
        stage('clone') { 
            steps {
              git credentialsId: 'bisssh', url: 'git@github.com:biswajitsundara/selenium-mocha-typescript.git'
            }
        }
        stage('install') { 
            steps {
               bat 'npm install'
            }
        }
        stage('test') { 
            steps {
                bat 'npm run test' 
            }
        }
    }
}
</pre>
* Here the credentialsId: `bisssh` refers to the credential that we have created in Jenkins
* Push the changes to github remote.


