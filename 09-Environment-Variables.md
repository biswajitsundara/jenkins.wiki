Environment variables are two types - `Global` & `Local`
* We can access the environment variables either `"${VARIABLE_NAME}"` or `"${env.VARIABLE_NAME}"`
* Please note, double quote is required. It will not work with single quotes `'${..}'`
* To print all the environment variables in Linux use the command `sh printenv`

## Global Environment Variables
* Global means these variables can be accessed in all the jobs
* Some examples are like current build status, build number, job name etc.
* Append `env-vars.html` to the server's URL to get the list of environment variables. 
* For a locally hosted Jenkins server, the URL would be: http://localhost:8080/env-vars.html.
<pre>
pipeline {
    
    agent any
    
    stages {
  
        stage('Test') {
          steps{
              echo "BUILD_NUMBER = ${BUILD_NUMBER}"
              echo "BUILD_ID = ${env.BUILD_ID}"
              echo "BUILD_DISPLAY_NAME = ${BUILD_DISPLAY_NAME}"
              echo "JOB_NAME = ${JOB_NAME}"
              echo "JOB_BASE_NAME = ${JOB_BASE_NAME}"
              echo "BUILD_TAG = ${BUILD_TAG}"
              echo "EXECUTOR_NUMBER = ${EXECUTOR_NUMBER}"
              echo "NODE_NAME = ${NODE_NAME}"
              echo "NODE_LABEL = ${NODE_LABELS}"
              echo "WORKSPACE = ${WORKSPACE}"
              echo "JENKINS_HOME = ${JENKINS_HOME}"
              bat 'echo JENKINS_URL %JENKINS_URL%'
              bat 'echo %BUILD_URL%'
            }    
          }    
    }
}
</pre>

## Local Environment Variables
* Local environment means these are local to the jobs and can't be accessed outside.
* The variables are declared under the environment block
* The variables can be used in any stage.

<pre>
pipeline {
    
    agent any
    
    environment {
        DB_USER_NAME = 'BISWAJIT'
        DB_NAME    = 'sql'
    }
    
    stages {
        stage('Build') {
            steps {
                echo "${DB_USER_NAME}"
                echo "${env.DB_NAME}"
            }
        }
        stage('Deploy') {
            steps {
                echo "${DB_USER_NAME}"
            }
        }
    }
}
</pre>

