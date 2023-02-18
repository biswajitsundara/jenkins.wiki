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