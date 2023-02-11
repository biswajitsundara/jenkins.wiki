Let's build a job that runs on node js platform

### Manage Plugins
* Go to Dashboard -> Manage Plugins -> System Configuration
* Click Manage Plugins -> Plugin Manager opens
* Click 'Available Plugins'
* Search for `NodeJS` and install

### Configure the job
* In Jenkins go to Dashboard -> New Item
* Click on `Freestyle project`
* Enter the job name without space `HelloGoogle`
* Click `OK`

### General
* Click on the Github project checkbox
* Enter project URL - `https://github.com/biswajitsundara/selenium-javascript/`
* Please note, here we shouldn't enter the url that we use to clone like HTTPS, SSH
* It's the url copied from the browser address bar

### Source Code Management
* Click on the `Git` checkbox
* Enter the RepositoryURL = `https://github.com/biswajitsundara/selenium-javascript.git`
* Branches to build = */master

### Build Steps
* Click on `Add Build Step` button
* Select option `Execute Windows batch command`
* Enter the command `npm install`
* Because here we need to install first and then execute the test
* Again click on `Add Build Step` button and select `Execute Windows batch command`
* Enter the command `npm run test`
* Click on Save to save the job.

### Execute the job
* On the left panel, click on Build Now to trigger the job
* It will display a progress bar while the job runs and then turn green/red
* Click on the job number -> build console from left panel to check the details

### How does it work
* First the Jenkins job will download the project to Jenkins workspace
* E.g in windows `D:\Users\biswa007\.jenkins\workspace\HelloGoogle`
* Then it will execute the batch command `npm install` to install the dependencies
* Then the command `npm run test` will execute the test.


