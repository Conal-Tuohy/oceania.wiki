# Installation:

## install packages
apt-get install apache2 tomcat7 git

## install xproc-z web application
wget --output-document=/var/lib/tomcat7/webapps/xproc-z.war https://github.com/Conal-Tuohy/XProc-Z/releases/download/1.0c/xproc-z.war

## configure website including proxy to tomcat
sudo nano /etc/apache2/sites-available/000-default.conf