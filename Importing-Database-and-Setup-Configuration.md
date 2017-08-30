### Setting up the database
1. Visit [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/) in your browser
2. In the left menu section, click on **New** to create a new database
3. Change the database name to **firstaide** 
4. Select the database **collation** to **utf8_general_ci**
5. Download [this](https://github.com/systers/FirstAide-web/tree/develop/docs/config/firstaide.sql) database schema from the repository
6. In the top menubar, click on **import** button, select this file and click **Go**
7. Click on **create** option
8. Visit [http://localhost/FirstAide-web/](http://localhost/FirstAide-web/) and see the application up and running.


### Setting up Twilio 
1. Sign up for free trial account on [Twilio](http://twilio.com)
2. Then follow getting started section [here](https://support.twilio.com/hc/en-us/articles/223136107-How-does-Twilio-s-Free-Trial-work-)
3. Add your phone number (SMS service must be available) [here](https://www.twilio.com/console/phone-numbers/incoming)
4. Add your account_sid, auth_token and Twilio phone number (the number you got from step 2) to ```includes/settings.php``` from twilio dashboard