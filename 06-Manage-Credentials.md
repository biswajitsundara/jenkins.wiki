* When we deal with private repositories then without credentials we can not connect to them.
* The old way is to connect using username/password. So let's not discuss that
* We need to use SSH credentials to connect Jenkins-Github

### Fetching the SSH keys of the system
* SSH keys are of two types - `private` & `public`
* You need to get the ssh keys of the server where Jenkins is running
* If you are running it on EC2 instance, Linux server then get it from there
* Get the private ssh key
<pre>
C:\Users\biswa007&gt; cd .ssh
C:\Users\biswa007\.ssh&gt; dir
C:\Users\biswa007\.ssh&gt; id_rsa
</pre>
* Get the public ssh key
<pre>
C:\Users\biswa007&gt; cd .ssh
C:\Users\biswa007\.ssh&gt; dir
C:\Users\biswa007\.ssh&gt; id_rsa.pub
</pre>

### Create credential in Jenkins
* Go to Dashboard -> Manage Jenkins
* Security -> Manage Credentials
* Under `domain` column hover on the text `global`
* Click on 'Add credentials'
* Select kind = `SSH Username with private key`
* Keep the scope = `Global (Jenkins, nodes, items, all child items, etc)`
* Enter id (enter anything as you like) = `bisssh`
* Description is optional but good to fill e.g `bis ssh key`
* Username = `the username of your github account`
* Select option Private Key - `Enter directly`
* Click on 'Add' button and add the private ssh key copied from above section
* Remember in Jenkins we need to add the private ssh key where the jenkins is running
* Enter pass phrase if it's used.
* That's it, the credential is set

### Manage credential in Github
* We need to use the public ssh key in github
* This can be done in two ways - `github user account` or `repository` level
* In github account (click on profile icon) -> Go to Settings
* SSH & GPG Keys -> Click on 'New SSH Key' and add the key
* This will add the key at user account level.
* Or go to the repository in this case `https://github.com/biswajitsundara/selenium-mocha-typescript`
* Go to `Settings` tab -> Deploy Keys -> Click `Add Deploy Key`
* Add the SSH key here.
* Remember in Git we need to add the public ssh key where the jenkins is running

### Generating the pipeline script
* Go to pipeline syntax
* Sample step = `git:Git`
* Repository url = `git@github.com:biswajitsundara/selenium-mocha-typescript.git`
* Remember here we need to provide the SSH url from the git repo
* Select the credentials from the drop down e.g `biswajit-ssh-key`
<pre>
git credentialsId: 'bisssh', url: 'git@github.com:biswajitsundara/selenium-mocha-typescript.git'
</pre>


### Create credential in Jenkins (Alternative)
* Above we have discussed how to create credential using SSH
* For Github it will work only SSH however for other apps we can connect using username/password also
* Dashboard -> Manage Jenkins -> Security -> Manage Credentials
* Under domains (global) -> Hover and click -> Add Credentials
* Kind - Username with password
* Scope - Global (Jenkins, nodes, items, all child items etc)
* username - `<your username>`
* password - `<your password>`
* ID - Leave it blank it will generate
* description - optional but mention it so if there are more users it's easy to identify

### Please note
* Let's say the Jenkins pipeline runs on kubernetes POD (agent)
* Then we don't have to set the SSH key in the kubernetes POD
* We can generate the SSH key in any system
* Put the private key in the Jenkins & public key in the github
* Then it will work
* Also note that in Jenkins credential, SSH key with passphrase doesn't work sometimes
* So try without passphrase if you encounter any issues.
