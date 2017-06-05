# Starting RPi from scratch  
+ freeRADIUS 802.1X Authentication
+ Pi-HOLE DNS Filtering/Ad-Blocking/DNS redirect
+ UNIFI CONTROLLER
+ LAMP
+ RPi edition.  
This list is compiled from my experience and various other guides in the public domain.  Message me if you don’t feel your guide has been properly credited here.  

## credits:  

- https://elkano.org/blog/debian-8-jessie-signatures-verified-public  

- key/https://stribika.github.io/2015/01/04/secure-secure-shell.html  

- http://www.lowefamily.com.au/2016/06/02/installing-ubiquiti-unifi-controller-5-on-raspberry-pi/  

- http://www.jeffgeerling.com/blog/2016/how-overclock-microsd-card-reader-on-raspberry-pi-3  

- http://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-microsd-card  

- https://jamielinux.com/docs/openssl-certificate-authority/introduction.html  

- https://dcamero.azurewebsites.net/freeradius-daloradius.html


## Using a 32GB Samsung EVO+ microsdhc card.  

https://www.amazon.com/Samsung-Class-Micro-Adapter-MB-MC32DA/dp/B00WR4IJBE/ref=pd_lpo_147_tr_t_3?_encoding=UTF8&psc=1&refRID=YNNYA3MCS35KVNRAP8CJ  

## Download the latest raspbian Jessie image here:

https://www.raspberrypi.org/downloads/raspbian/  

## Get win32diskimager here:

https://sourceforge.net/projects/win32diskimager/

### Burn the image to the card

### Boot your pi

## Start optimizing (optional and you should probably have a heatsink if you want to do this)  


### Overclock the card reader

    sudo bash -c 'printf "dtoverlay=sdhost,overclock_50=100\n" >> /boot/config.txt'
### Overclock the pi
    sudo nano /boot/config.txt
### add these lines:  

    arm_freq=1350
    over_voltage=6  

## reboot the pi

## Get updates:
    sudo apt-get update  

    sudo apt-get upgrade  

### Wait, could take 10 mins or so   

## make sure firmware updates are applied:  

    sudo apt-get install rpi-update && echo Y | sudo rpi-update  

## I prefer to do this all from another workstation over ssh so using putty, superPUTTY, secureCRT or whatever terminal emulator you want, ssh into your pi
    ssh pi@<pi IP address>

## to me, the most important first steps include
### setting a ridiculously long root password
    sudo passwd root
+ add your root password
+ confirm your root password  

## setting the pi user password to something other than raspberry  

    sudo passwd

+ add your user password
+ confirm your user password

## updating openssl to the version from Jessie-backports repository because its usually way more current than the one in debian-stable
## To do that we add the Jessie backports repo

    sudo nano /etc/apt/sources.list
    deb http://ftp.debian.org/debian jessie-backports main
    save and exit nano

## Login as root with the password you created above  


## Add the debian keyrings you’ll need (as root)

    wget -O - https://ftp-master.debian.org/keys/archive-key-8.asc | apt-key add -
    wget -O - https://ftp-master.debian.org/keys/archive-key-8-security.asc | apt-key add -
    apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8B48AD6246925553
    aptitude install debian-keyring debian-archive-keyring
    apt-get update to update the package lists  

### Type exit to go back to the normal pi user from root  

    sudo apt-get –t jessie-backports install openssl
## Now you’ve got a much more current version of openssl than the one which ships with debian

### It's not a good idea to compile openssl from source and install it, it will break most everything that uses ssl so ive settled on just installing the backports package

## Now we’ve got a pile of dependencies to tackle to get Webmin (very optional and I don’t recommend using it), gdebi, UFW, freeRADIUS, and other software installed.
    sudo apt-get install gdebi
## Gdebi makes it a lot easier to install packages because it builds dependencies and has them installed
    sudo apt-get install ufw
## Install the firewall, and be prepared to have to access the pi locally instead of over the network as you configure rules and break your connectivity a couple times.I prefer to block everything and allow from a select few local ports for various services as needed, but wait to see whats broken and then unblock afterwards.
    sudo ufw enable
### Enables the firewall

## Optional SSH allow/deny

## This syntax can be used for every different port you need, we are just configuring port 22 right now for ssh
### Allow from current computer only
    sudo ufw deny from <your routers ip address> to any port 22
    sudo ufw allow from <your computers ip address> to any port 22
    sudo ufw deny 22
### This will give you ssh access from the computer youre currently using to remotely access the pi and no other location can connect via ssh

### Allow from the local network your computer is on but not from the internet
    sudo ufw deny from <your routers ip address> to any port 22
    sudo ufw allow from <your local lan for example 192.168.1.0/24> to any port 22
    sudo ufw deny 22
### Find the latest version of webmin and download it (optional, not recommended but can be useful for people who don’t have a ton of familiarity with nix systems)
    cd /tmp
    wget https://prdownloads.sourceforge.net/webadmin/webmin_1.820_all.deb
    sudo gdebi webmin_1.820_all.deb
# restrict webmin access through the firewall:
## Optional webmin allow/deny
## This syntax can be used for every different port you need, we are just configuring port 10000 right now for webmin
### Allow from current computer only
    sudo ufw deny from <your routers ip address> to any port 10000
    sudo ufw allow from <your computers ip address> to any port 10000
    sudo ufw deny 10000
### This will give you webmin access from the computer youre currently using to remotely access the pi and no other location can connect via webmin
## Allow from the local network your computer is on but not from the internet
    sudo ufw deny from <your routers ip address> to any port 10000
    sudo ufw allow from <your local lan for example 192.168.1.0/24> to any port 10000
    sudo ufw deny 10000

## We should probably stop here and talk about SSH hardening and restricted access.  There are a number of good guides out there for disallowing bad ciphers, certificate authentication, hardening, etc… Here’s what I choose to use:

https://stribika.github.io/2015/01/04/secure-secure-shell.html

## read through this so you understand what you’re doing, or just copy the relevant configs
## using google authenticator for time based one time passwords is a good idea as well.
## for google authenticator to work properly you need to make sure your ntp configuration is such that the time for the pi is always close to real time or you’ll get locked out.
## Google Authenticator configuration:
ADD THIS LATER
### okay, at this point we’ve gotten the pi configured to the point the PI is safely overclocked (YMMV), SSH access is limited, you can manage it from webmin if you choose, and some dependencies taken care of towards the rest of the install.  What we can do now is start to build freeRADIUS + DaloRADIUS, install our ad-blocker (pi-hole) or continue with general RPi configuration.  I also use Ubiquiti Unifi access points so I install the controller onto a raspberry pi as well.

## Unifi Configuration:
    echo 'deb http://www.ubnt.com/downloads/unifi/debian unifi5 ubiquiti' | sudo tee -a /etc/apt/sources.list.d/ubnt.list > /dev/null
    sudo apt-key adv --keyserver keyserver.ubuntu.com --recv C0A52C50
    sudo apt-get update
    sudo apt-get install unifi -y
    echo 'ENABLE_MONGODB=no' | sudo tee -a /etc/mongodb.conf > /dev/null
### This last part will make sure you don’t have a running mongodb instance youre not using
### go to

https://your-pi-address:8443/manage/wizard

### create a ubiquiti account or login to your existing one, adopt and configure your devices, or wait until we’ve got radius configured
### Install git
### We will use github for a few other things so may as well install git
    sudo apt-get install git
### Pi-Hole DNS filtering configuration
    curl -L https://install.pi-hole.net | bash   

This is the automated install, you can optionally clone the github repo and do it that way as its not generally a good idea to use anything from the web that ends in | bash
## After installation there are a few things you can do, most importantly uninstall lighttpd.
    sudo apt-get remove lighttpd -y
### We will be using apache for other things so its all good to remove lighttpd

### Install Apache, enable SSL and some other stuff we will need later
    sudo apt-get install apache2 -y
    sudo apt-get install php5 libapache2-mod-php5 php5-mysql php5-gd php-pear php-db
    sudo ln -s /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-enabled/
    sudo a2enmod ssl
    sudo a2enmod rewrite
    sudo service apache2 restart

### Navigate to
 https://your-pi-ip-address/admin to check that pi-hole is functioning correctly
### Click on whitelist and make sure you can type a domain and whitelist it
### Click on blacklist and make sure you can type a domain and blacklist it

## Install MySQL for your freeRADIUS install
    sudo apt-get install mysql-server
    ignore the root password prompts we will set all that later
    sudo mysql_secure_installation
## This is where we will set up a root password for your mysql and do a bit to secure the installation. Set a new root password 32 characters in length, preferably using a random generator
    disallow remote access - yes
    remove anonymous user --yes
    remove test database -yes  


## Now we need to grab the latest 3.1.12 version of freeRADIUS from github and compile it from source.  This can be frustrating, but is easy in the end. Lots of dependencies you may or may not use in this one, but this does work to get it installed easily.

    mkdir /home/pi/radius
    cd /home/pi/radius
    git init
    git clone -b v3.1.x --single-branch https://github.com/FreeRADIUS/freeradius-server.git

### We don’t use the 4.0 branch yet as it’s only in development and the v3.1.x branch is still getting some updates to help functionality

    cd freeradius-server/
    sudo apt-get -t jessie-backports libssl-dev -y
    sudo apt-get install fakeroot build-essential dpkg-dev quilt debhelper libcurl4-openssl-dev libcap-dev libgdbm-dev libiodbc2-dev libjson0-dev libkrb5-dev libldap2-dev libpam0g-dev libpcap-dev libperl-dev libpq-dev libreadline-dev libsasl2-dev libsqlite3-dev libssl-dev libtalloc-dev libwbclient-dev libyubikey-dev libykclient-dev libmemcached-dev libhiredis-dev python-dev samba-dev libkqueue-dev ruby-full apache2 php5 libapache2-mod-php5 php5-mysql php5-gd php-pear php-db libpcre3 libpcre3-dev libc6-dbg libtalloc2-dbg libpcapnav0 libmysqlclient-dev ruby-full snmp snmp-mibs-downloader
sudo apt-get install postfix

### This makes a lot of stuff work better by not erroring out when it needs to send a mail to the user or root account

    ./configure

### This will take a while and when its done you need to read the config.log file to see if there are any missing dependencies. If config.log doesn’t show any unmet dependencies you can see go to the next step

    make

### Same as with configure, watch the output on the screen for failure and warning messages. If make doesn’t error out you can proceed to the next step

    sudo make install

### This will install freeRADIUS 3.1.2 as of the writing of this guide. It will take 20 mins

### Start freeRADIUS to see if it works

    sudo radiusd -X

## Check to see if it starts all the way if it does, great we can go configure it for our uses

## Install DaloRADIUS

    cd /home/pi/radius
    git clone https://github.com/lirantal/daloradius.git
    sudo mkdir /usr/share/daloradius
    sudo cp -r daloradius/* /usr/share/daloradius/
    sudo chown -R www-data:www-data /usr/share/daloradius/

### We will configure daloradius further later

## Create the sql tables for your radius and daloradius installs

    mysql -u root -p
    create database raddb;
    create user raduser@localhost identified by "CREATE A 32 CHARACTER PASSWORD HERE";
    grant all on raddb.* to raduser@localhost;
    grant super on *.* to raduser@localhost;
    exit
    sudo mysql -u raduser -p
    use raddb;
    source /usr/local/etc/raddb/mods-config/sql/main/mysql/schema.sql
    show tables;
    source /usr/share/daloradius/contrib/db/mysql-daloradius.sql
    show tables;
    exit

## Now we have to edit the daloradius files to be able to open the database and use it that we configured previously

    sudo nano /usr/share/daloradius/library/daloradius

### Edit these fields:

    $configValues['FREERADIUS_VERSION'] = '2';
    $configValues['CONFIG_DB_ENGINE'] = 'mysqli';
    $configValues['CONFIG_DB_HOST'] = 'localhost';
    $configValues['CONFIG_DB_PORT'] = '3306';
    $configValues['CONFIG_DB_USER'] = 'raduser';
    $configValues['CONFIG_DB_PASS'] = 'YOUR 32 CHARACTER PASSWORD';
    $configValues['CONFIG_DB_NAME'] = 'raddb';
    $configValues['CONFIG_FILE_RADIUS_PROXY'] = '/usr/local/etc/raddb/proxy.conf';
    $configValues['CONFIG_PATH_RADIUS_DICT'] = '/usr/share/freeradius/freeradius';
    $configValues['CONFIG_PATH_DALO_VARIABLE_DATA'] = '/usr/share/daloradius/var';
    $configValues['CONFIG_IFACE_PASSWORD_HIDDEN'] = 'yes';

### Create the daloradius configuration page and soft link it to the enabled configuration for apache2

    sudo nano /etc/apache2/conf-available/dalo.conf
    alias /dalo /usr/share/daloradius/
    <Directory /usr/share/daloradius/>
    AuthType Basic
    AuthName "GET OUT IF YOURE NOT AUTHORIZED, THIS CONNECTION IS MONITORED VERY CLOSELY"
    AuthUserFile /etc/apache2/passwd/passwords
    Require valid-user
    #SSLRequireSSL
    DirectoryIndex login.php
    </Directory>

### now create a soft link to the conf-enabled folder

    sudo ln -s /etc/apache2/conf-available/dalo.conf /etc/apache2/conf-enabled/

## We created a protected directory there so we need to go create a user that can access that directory

### create a password file

    sudo htpasswd -c /etc/apache2/passwd/passwords  <USERNAME>

### create and confirm your password for accessing the daloradius directory

### add another user

    sudo htpasswd /etc/apache2/passwd/passwords <NEW USERNAME>

### enter and confirm your password

### restart apache2
    sudo service apache2 restart
 login to: `https://yourPI-ip-address/dalo`

### enter the user and password you made previously with htpasswd

login to daloradius
    username administrator
    password radius

### change the default daloradius password
    navigate to Config
    under operator info change the Operator Password
logout and test the new operator password

### set radiusd to start on boot

    sudo nano /etc/init.d/radiusd

copy the text from the file here: https://whateverthefileis.com
    chmod a+x radius
    sudo apt-get install rcconf
    sudo rcconf

### scroll down to the bottom of the page and enable radius

## Other Utilities:  

### screentfetch

    sudo apt-get install screenfetch -y
    sudo nano ~/.bashrc

### add this to the bottom of the file

    if [ -f /usr/bin/screenfetch ]; then screenfetch; fi

# google authenticator

this is used to generate time-based one-time passwords for remote access
You can use it for freeRADIUS authentication as well, but outside the scope of this guide.
because of the security implications of distributing a pre-configured image with google authenticator baked in I wont include it, but I do suggest installing it to restrict ssh access further.
### Cacti network monitoring

a very useful network monitoring system with a large community and ample documentation to configure for monitoring everything on your network

### Icinga2 + Nagios plugins + Icinga2web

similar to Cacti in function, large plugin and expandability.

## Some Additional Configuration with Webmin

webmin is not secure by default, and really not secure at all.  I included it in this guide to help people without a ton of Linux experience to use because its convenient

### Change theme to one that’s more usable

click on webmin configuration
+ select Authentic Theme
+ click change
wait 30 seconds and reload webmin

### Change authentication options

+ click on webmin configuration
+ click on authenticator
make sure enable password timeouts is selected
+ check block hosts with more than 5 failed logins and add at least 6000 seconds
+ check block users with more than 10 failed logins and add at least 60000 seconds
+ check yes for log failures to syslog
+ check the box for Auto-logout after 10 minutes of inactivity
+ make sure ‘’offer to remember login permanently’’ is NOT checked
+ check the box for Show real hostname instead of name from URL
+ check the box for Limit sessions to the same client IP address
+ leave the record logins and logouts in Utmp unchecked
+ under pre-login banner select No pre-login page
+ for local authentication check ‘’always require username and password’’

### IP Access Control

+ click on webmin configuration
+ click on IP Access Control
+ check ‘’only allow from listed addresses’’
+ add the ip address of your main workstation and any others you want to use
+ click save
you can also set up certificate based logins to enhance security.  I’d recommend once you’re familiar with the CLI enough to just get rid of webmin and close up the firewall.  Webmin isn’t secure, but it is convenient.

# Optional freeRADIUS configuration

by default, using freeRADIUS provides more granular control over network access but does not use the most secure access methods.  There are multiple ways to configure a certificate authority to enable EAP-TLS, PEAP and EAP-TTLS.  Using those methods the encryption keys used by each connected client to the wireless network are generated every time the user connects and disconnects which makes them siginificantly harder to hack.
