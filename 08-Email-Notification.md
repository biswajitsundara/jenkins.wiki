We can configure the email notification to be sent from Jenkins when the build fails.
* In enterprise level we will have to get the email configuration details from the IT team
* Here we can configure the `gmail account` to send the email notification.
* Earlier in Gmail we need to enable the less secure option to use via third party apps
* Now that option is not available and we need to generate one key for the app

### Configure Gmail account
1. Log in to your `google account`
1. Click on `Manage your google account`
1. Go to `Security` -> By default 2 step verification is off
1. Click on it to turn on
1. Go through all the steps and click on `turn on`
1. Now come back to the same place and check below 2 step authentication
1. `App passwords` item displays -> Click on it
1. Click on `Select app` -> Other (custom name)
1. Enter the Name = `JenkinsApp` -> Click `Generate`
1. A password will be generated - E.g `z2njsjdflvbd7jw`
1. Copy the code and click `Done`
1. Go back to the same place
1. we will see `app password = 1 password`

### Configure Jenkins
1. Go to Dashboard -> Manage Jenkins -> System Configuration -> Configure System
1. `System Admin e-mail address` : seleniumbis007@gmail.com
1. If we don't set this email address, the from email will display as `not configured`
1. Go to the section `E-mail Notification`
1. SMTP server = `smtp.gmail.com`
1. Click on advanced button
1. `Tick` Use SMTP Authentication
1. Enter Username = `gmail username`
1. Enter password = `<app apssword created above section>`
1. Tick Use SSL, TLS
1. Port = `465`

### Test the configuration
1. This is one time activity that we can test the email configuration
1. `Tick` Test configuration by sending test e-mail
1. Test email recipient = `seleniumbis007@gmail.com`
1. Click on `Test configuration`
1. This will send an email If the configuration is correct and display the status
1. `Email was successfully sent` status is displayed if the connection is successful
1. Uncheck the test configuration and save the job

### Configure the job
1. Let's say we want to add the email notification step 
1. Open any free style job (E.g Hello Java)
1. Go to `Post Build Actions`
1. E-mail Notification: `Ricipients bismail@gmail.com`
1. Tick `send email for every unstable build`
1. The job should fail then only the email will trigger
1. Add some code may be running an incorrect file `java HelloWorld1.java`
1. Click on `Build now`
1. The email notification is sent to the email id provided
1. Go to the job console -
1. At the last we will see Sending e-mails to: `bismail@gmail.com`

