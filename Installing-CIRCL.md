# Dependencies

* ElasticSearch (https://www.elastic.co/downloads)
* LibreOffice (https://www.libreoffice.org/)
* wkhtmltox (http://wkhtmltopdf.org/downloads.html)

## Optional dependencies

* LDAP (not yet documented)

# Development env

The main development OS is Linux, it is therefore the recommended OS.
To help deployment we provide a VirtualBox VM to the following link:
http://doc.circl.ch/vms/dev.ova

More info on this page [[Using the VM]]

## Linux (ubuntu)

**install Ubuntu**

**install OS dependencies**

    $ apt-get install git openjdk-7-jre libreoffice imagemagick libpq-dev pdftk

**install elasticsearch**

go to https://www.elastic.co/downloads and copy the link to .dev file

    $ wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/deb/elasticsearch/2.2.1/elasticsearch-2.2.1.deb # (for example)
    $ sudo dpkg -i elasticsearch-2.2.1.deb

**install stable wkhtmltox**

    $ wget http://download.gna.org/wkhtmltopdf/0.12/0.12.3/wkhtmltox-0.12.3_linux-generic-amd64.tar.xz
    $ tar -xvf wkhtmltox-0.12.3_linux-generic-amd64.tar.xz
    $ sudo cp wkhtmltox/bin/* /usr/local/bin/
    $ sudo cp wkhtmltox/lib/* /usr/local/lib/
    $ sudo cp wkhtmltox/include/* /usr/local/include/
    $ sudo cp wkhtmltox/share/* /usr/local/share/

**install rvm (rvm.io for up to date command line)**

    $ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
    $ \curl -sSL https://get.rvm.io | bash -s stable

**clone circl from github**

    $ git clone https://github.com/theoo/circl.git

**jump into the cloned directory and switch to develop branch**

    $ cd circl
    $ git checkout develop

**install ruby**

    $ rvm install ruby-2.1.2

**install app ruby dependencies**

    $ bundle

**setup Postgres**

    $ sudo su postgres
    $ psql
    # CREATE ROLE circl WITH PASSWORD 'directory';
    # ALTER ROLE circl WITH login;
    # ALTER ROLE circl WITH createdb;
    # (CTRL+D)
    $ (CTRL+D)

**create basic configuration**

    $ cd config
    $ cp configuration.reference.yml configuration.yml
    $ cp database.example database.yml
    $ cp secrets.example secrets.yml
    $ vim configuration.yml
    change hostname, disable LDAP and geolocalization
    $ vim database.yml
    change password to required database (at least development and test)
    $ rake secret
    copy the line to secrets.yml using
    $ vim secrets.yml

**create database schema and seed database**

    $ rake db:schema:load
    $ rake db:seed
    $ rake db:stored_procedures:load

**create first admin user**

    $ rake db:seed:admin_user[admin@example.com,R4ndomPa$$word]
    please set a real password instead...

**index the directory**

    $ rake elasticsearch:sync

**start circl**

    $ passenger start

**access circl for the first time**

    http://localhost:3000

## Mac OS X

todo by a hipster or rich developer

## Windows

todo by a fearless developer

# Production env
todo