## Requirements
1. Apache server 2.4+
2. PHP 7+ 
3. MySQL 5.5+
4. PHPMyAdmin 4.7+
5. Composer 1+
6. nodejs 6.11+
7. npm 4+

For other packages and dependencies refer composer.json and package.json.

## Setup Environment Guidelines
**Note**:
- For Linux lovers, install Xampp and use install.sh file to install all the dependencies
```
chmod -R 777 cache/
./install.sh
```
- For Windows use '[Linux on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/install_guide)'
         


1. Install Xampp - for PHP, Apache, MySQL and PHPMyAdmin. Download Xampp from [here](https://www.apachefriends.org/download.html)
2. Install composer from [here](https://getcomposer.org/doc/00-intro.md#installation-linux-unix-osx) 
3. Install nodejs and npm - [Linux](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions) | [OS X](https://nodejs.org/en/download/package-manager/#macos)
4. Clone the repository to the htdocs directory of Xampp
```
cd /path/to/htdocs
git clone https://github.com/systers/FirstAide-web
cd FirstAide-web
```
5. Installing composer dependencies
```
composer update
```
6. Installing node packages
```
sudo npm install -g gulp-cli
npm install
```
7. Updating permissions for cache directory
```
sudo chmod -R 777 cache/
```
8. Minification of CSS
```
gulp
```
9. Open Xampp and start Apache and Mysql server
10. Import database and add configuration using guidelines given [here](https://github.com/systers/FirstAide-web/wiki/Importing-Database-and-Setup-Configuration)
11. Visit [http://localhost/FirstAide-web/](http://localhost/FirstAide-web/) and start using the application.






