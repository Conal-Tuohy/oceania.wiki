# Installation:

## add site name as alias for localhost
in /etc/hosts:
127.0.0.1 localhost oceania.digital


## install necessary packages
apt-get install unzip curl apache2 tomcat7 git

## install Fuseki SPARQL store

mkdir -p /etc/fuseki/configuration
chown -R tomcat7:tomcat7 /etc/fuseki

create /etc/fuseki/config.ttl with owner tomcat7

download jena tarball, unzip fuseki.war and copy to /var/lib/tomcat7/webapps

## install xproc-z web application server
wget --output-document=/var/lib/tomcat7/webapps/xproc-z.war https://github.com/Conal-Tuohy/XProc-Z/releases/download/1.0c/xproc-z.war

## install xproc pipelines
mkdir /etc/xproc-z


## configure website including proxy to tomcat, CORS
a2enmod proxy_http headers
nano /etc/apache2/sites-available/000-default.conf
service apache2 restart

## TODO
* configure front end cache
* configure authentication

