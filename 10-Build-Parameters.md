A build parameter allows us to pass data into our Jenkins jobs.
* Using build parameters, we can pass any data we want.
* E.g git branch name, secret credentials, hostnames and ports, and so on. 
* Any Jenkins job or pipeline can be parameterized.
* The `parameters` block contains all the build parameters
* Please note all the values will be string

## Boolean
* The boolean parameter will create a checkbox that the user can `check` or `uncheck`
* If it's checked then the value is `true` else the value is `false`
* However if we want to validate then we will have to use the method `toBoolean()`
* That's because all the parameters are string data type by default
<pre>
 parameters {
    booleanParam(name: 'TOGGLE', defaultValue: true, description: 'Toggle this value')
   }
 
stage('Display') {
      steps {
         echo "Toggle: ${params.TOGGLE}"
      }
   }
 
stage('Conditions') {
     steps {
         script{
            if("${params.TOGGLE}".toBoolean()){
               echo 'Toggle is ON'
            } 
            else{
                echo 'Toggle is off'
            }
          }
      }
  }
</pre>
* We can have a choice parameter with true/false and then validate using `.toBoolean` also
<pre>
choice( name: 'UAT', choices: ['true' , 'false'], description: 'UAT')

script{
    if(UAT.toBoolean()){
         echo 'UAT Test'
    } 
}
</pre>

## String
Let's say we want to pass the URL to the Jenkins job.
<pre>
parameters {
   string(name: 'AppURL', defaultValue: 'http://localhost:8000', description: 'Enter the application URL')
  }

stage('Test') {
   steps{
       script{
         testscript = "npm run test -- -- --${params.AppURL}"
       }
             
       echo "${testscript}"
       echo "Build Status ${currentBuild.currentResult}"
       echo "${env.BUILD_URL} has result success"
    } 
  }
</pre>

## Choice Parameter
This will create a drop down of options and the user can select one option while building the job.

<pre>
parameters {
   choice(name: 'UserType', choices: ['Admin', 'Customer', 'Manager'], description: 'Enter the user type')
  }

stage('Test') {
   steps{
       script{
         if("${params.UserType}"== 'Manager'){
           echo 'Manager mode is ON'
          }
       }
             
       echo "${params.UserType}"
       
    } 
  }
</pre>

## Text Parameter
This is for long text input, it will create a text area field in the build page and we can enter the text to be fed to the job.
<pre>
 text(name: 'BIOGRAPHY', defaultValue: '', description: 'Enter some information about the person')

 steps{
   echo "Biography: ${params.BIOGRAPHY}"
 }
</pre>

## Password
We can provide the password to the job using this field.
<pre>
  password(name: 'PASSWORD', defaultValue: 'SECRET', description: 'Enter a password')
  steps{
    echo "Password: ${params.PASSWORD}"
  }
</pre>