### 1. Download the WAR file
* Go to Jenkins site and download the war file
* https://updates.jenkins.io/download/war/
* The other option is to install jenkins as a software

### 2. Execute the WAR file
* Go to the folder where the war file is downloaded
* Run the command `java -jar jenkins.war `

### 3. Setup Jenkins
* Go to http://localhost:8080
* Since this is the first login
* The setup screens will appear

### 4. Setup Screen - Unlock Jenkins
* On the screen it displays the location from where to get the initial password 
* E.g `D:\Users\biswa007\.jenkins\secrets\initialAdminPassword`
* Enter the password and then click `continue`

### 5. Setup Screen - Customize Jenkins
* By default the 'Install Suggested Plugins' is selected
* Click on that

### 6. Setup Screen - Create First Admin User
* Username: anyusername
* Password: anypassword
* Fullname: yourname
* Email: youremail@gmail.com

### 7. Setup Screen -Instance Configuration
* The default url shows - http://localhost:8080/
* No need to change, click `Save and Finish` button

### 8. Setup Screen - Completed
* The message displays `Jenkins is Ready`
* Click on `Start Using Jenkins` button

