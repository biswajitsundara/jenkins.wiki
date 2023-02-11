Let's build a jenkins job that gets the code from github and runs periodically.

### Configure the job
* In Jenkins go to `Dashboard` -> New Item
* Click on `Freestyle project`

### General
* Click on the `Github project` checkbox
* Enter project URL - `https://github.com/bis-test/HelloJava/`
* Please note, here we shouldn't enter the url that we use to clone like HTTPS, SSH
* It's the url copied from the browser address bar

### Source Code Management
* Click on the `Git` checkbox
* Enter the RepositoryURL = `https://github.com/bis-test/HelloJava`
* Branches to build = `*/master`

### Build Triggers - Periodically
* We can schedule the job to trigger automatically.
* Option `Build Periodically` will trigger based on the clock
* Means it will trigger daily, monthly, hourly, after few minutes etc.
* E.g `H/5 * * * *` will trigger the job every 5 minutes

### Build Triggers - Poll SCM
* Option `Poll Scm` will check the git repo as per the specified interval
* The schedule `H/5 * * * *` will check git repo every 5 minutes
* If there are any changes then it will trigger the job else it won't
* When we open the job, we can see the `Git Polling Log`
* We can see there that it's checking the repository to see if any updates are pushed

### Build Steps
* Click on `Add Build Step` button
* Select option `Execute Windows batch command`
* Enter the below commands
<pre>
javac src/demo/HelloJava.java
java src/demo/HelloJava.java
</pre>
* Click on `Save` to save the job.

### Execute the job
* On the left panel, click on `Build Now` to trigger the job
* Under build history we can see the status when the job runs
* If it's green means it's successful and red means it has errors.

### Check the job details
* Click on the job number
* Then once the job history opens, click on build console from left panel.
* It will display the job details.
