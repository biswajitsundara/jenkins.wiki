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

### Create the job
* Go to Dashboard -> New Item 
* Enter the jobname without space -> Pipeline -> OK

### Configure the job
* General -> Github project -> Project url = `https://github.com/biswajitsundara/selenium-mocha-typescript/`
* Pipeline definition = `Pipeline script from SCM`
* SCM = `Git`
* Repository url = `git@github.com:biswajitsundara/selenium-mocha-typescript.git`
* Credentials = `biswajit-ssh-key` (that we have created)
* Branch = `*/master` (change it if we need to use other branch)
* Script Path = `Jenkinsfile` (file name of the Jenkins pipeline script that's in github)
* Save -> Build Now  

