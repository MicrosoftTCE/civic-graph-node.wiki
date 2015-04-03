
### 0. Did you set up the [Environment?](https://github.com/microsoftny/civic-graph/wiki/Setting-up-the-Environment)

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
5. Update the credentials.js file with the localhost login.
If you are a collaborator, you will have received the 'cleardb' credentials so you can update those, too.
If both are localhost, you'll still be able to run it locally.
```
exports.cred = {
    'cleardb' : { //you will be provided these credentials if you are a collaborator
      port: 3306,
      host: 'localhost',
      user: 'root',
      password: 'root',
      database: 'cdb_c7da98943c'
    },
    'localhost' : {
      port: 3306,
      host: 'localhost',
      user: 'root', 
      password: 'root', //you can change this password in your local phpmyadmin
      database: 'cdb_c7da98943c'
    }
};
```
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
3. Your terminal (if you're using one will look like this)
```
> athena-express@0.0.1 start /directory/leading/to/civic/graph/repo
> node ./bin/www

GET / 304 630ms
GET /stylesheets/custom/reset.css 304 10ms
GET /stylesheets/custom/normalize.css 304 9ms
GET /stylesheets/metro/css/metro-bootstrap.css 304 8ms
GET /stylesheets/metro/css/metro-bootstrap-responsive.css 304 8ms
GET /stylesheets/metro/min/iconFont.min.css 304 10ms
GET /stylesheets/font-awesome/css/font-awesome.css 304 10ms
GET /stylesheets/custom/style.css 304 2ms
GET /stylesheets/custom/herograph.css 304 4ms
GET /stylesheets/custom/checkboxes.css 304 3ms
GET /stylesheets/custom/footer.css 304 2ms
GET /scripts/underscore-min.js 304 2ms
GET /stylesheets/custom/left-nav.css 304 5ms
GET /stylesheets/custom/developer-style.css 304 5ms
GET /scripts/vis.js 404 98ms - 2.92kb
GET /images/ms_logo.png 304 1ms
GET /stylesheets/font-awesome/fonts/fontawesome-webfont.woff?v=4.1.0 304 1ms
GET /stylesheets/custom/reset.css 304 15ms
GET /stylesheets/custom/normalize.css 304 13ms
GET /stylesheets/metro/css/metro-bootstrap-responsive.css 304 15ms
GET /stylesheets/metro/css/metro-bootstrap.css 304 15ms
GET /stylesheets/font-awesome/css/font-awesome.css 304 10ms
GET /stylesheets/metro/min/iconFont.min.css 304 18ms
GET /stylesheets/custom/style.css 304 2ms
GET /stylesheets/custom/herograph.css 304 2ms
GET /stylesheets/custom/checkboxes.css 304 2ms
GET /stylesheets/custom/footer.css 304 3ms
GET /stylesheets/custom/left-nav.css 304 3ms
GET /stylesheets/custom/developer-style.css 304 2ms
GET /scripts/underscore-min.map 304 1ms
GET / 200 332ms - 7.64kb
GET /stylesheets/custom/normalize.css 304 14ms
GET /stylesheets/custom/reset.css 304 12ms
GET /stylesheets/metro/css/metro-bootstrap.css 304 9ms
GET /stylesheets/metro/css/metro-bootstrap-responsive.css 304 26ms
GET /stylesheets/metro/min/iconFont.min.css 304 32ms
GET /stylesheets/font-awesome/css/font-awesome.css 304 36ms
GET /stylesheets/custom/herograph.css 304 10ms
GET /stylesheets/custom/footer.css 304 9ms
GET /stylesheets/custom/checkboxes.css 304 7ms
GET /stylesheets/custom/style.css 304 7ms
GET /stylesheets/custom/left-nav.css 304 6ms
GET /stylesheets/custom/developer-style.css 304 6ms
GET /scripts/underscore-min.js 304 18ms
GET /scripts/visualization.js 200 29ms - 127.77kb
GET /images/ms_logo.png 304 5ms
GET /athena 200 178ms - 1.59mb
GET /scripts/underscore-min.map 304 1ms 
```