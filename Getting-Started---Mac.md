## Setting up the Environment


### 1. Cloning the repository

```
git clone https://github.com/microsoftny/civic-graph.git
```
### 2. Setting up your Local Environment
1. Turn on your Stack Server (WAMP/MAMP)
2. Inside a browser, access the database's dashboard with:
```
localhost:8888/phpMyAdmin/?lang=en
```
3. [optional] If you would like to change your root password, you can do so in your localhost.
4. Navigate to the config.inc.php file to retrieve your local database's credentials. (For MACOSX the config.inc.php file is in applications/mamp/bin/phpMyAdmin/)
```
applications/mamp/phpMyAdmin/config.inc.php
```

 ![Alt Text](https://raw.githubusercontent.com/microsoftny/athena-civic/master/screenshots/setup-mac/configinc.png "Config.inc.php Screenshot")
5. Update the credentials.js file with the localhost login so it looks like this:

 ![Alt Text](https://raw.githubusercontent.com/microsoftny/athena-civic/master/screenshots/setup-mac/credentialsjs.png "Credentials Screenshot")
6. If you're a collaborator, you will be provided the cleardb credentials.
7. Execute the mysqllocal.js script to parse the database
```
node mysqllocal
```
### 3. Running the Application 

1. While inside the repo folder, execute the following command:
```
npm start
```
2. Launch the application in a browser:
```
http://localhost:3000
```
