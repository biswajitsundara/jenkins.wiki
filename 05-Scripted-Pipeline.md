* There are two types of pipelines - `Declarative` and `Scripted`
* In this example we will see Declarative pipeline.
* Declarative means the pipeline script we write in the job itself.

### Create the pipeline
* Go to Dashboard -> New Item 
* Enter a job name without space
* Select `Pipeline`-> OK

### General
* Select Github project
* Enter the Project url = `https://github.com/biswajitsundara/selenium-mocha-typescript/`

### Pipeline
* Under pipeline select the drop down `Pipeline script`
* Copy paste the below code
<pre>
node {

    stage('init') { 
       bat 'node -v'
    }
    stage('clone') {
        git 'https://github.com/biswajitsundara/selenium-mocha-typescript.git'
    }
    stage('install') {
        bat 'npm install'
    }
    stage('test') {
        bat 'npm run test'
    }
}
</pre>

* `Save` and then `Build Now`

### Notes
* Here the starting text `node` is not for nodejs, this is the jenkins pipeline syntax
* For executing the commands in windows we are using `bat`, for linux/unix we need to use `sh`
* Click on the `Pipeline Syntax` to generate the pipeline commands
* E.g we can generate the commands by selecting sample step `git:Git` or `bat:Windows batch script` 