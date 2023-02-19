We can have conditional flows inside Jenkins job.

## When
If we want to execute/skip a particular step based on a condition then we can use `When`
* The below stage will be executed and the name parameter will be printed only if the job status becomes failure
* If the current result is Success then the stage will be skipped and the steps won't be executed.
* This is really helpful if we want to perform any task based on a condition.
* Inside expression we can check parameters also `expression {"${params.name}" == 'Biswajit'}`
<pre>
 stage('Build Check') {
      when {
         expression {"${currentBuild.currentResult}" == 'FAILURE'}
      }
      steps{
              echo 'Greetings ${params.name}'
      }                   
} 
</pre>