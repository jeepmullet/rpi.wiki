
Starting RPi from scratch for RADIUS, Pi-HOLE, UNIFI CONTROLLER, LAMP… YDNS edition.  This list is compiled from my experience and various other guides in the public domain.  Message me if you don&#39;t feel your guide has been properly credited here.

credits:

-
``` - [https://elkano.org/blog/debian-8-jessie-signatures-verified-public](https://elkano.org/blog/debian-8-jessie-signatures-verified-public%20key/)
- [key/](https://elkano.org/blog/debian-8-jessie-signatures-verified-public%20key/) [https://stribika.github.io/2015/01/04/secure-secure-shell.html](https://stribika.github.io/2015/01/04/secure-secure-shell.html)
- [http://www.lowefamily.com.au/2016/06/02/installing-ubiquiti-unifi-controller-5-on-raspberry-pi/](http://www.lowefamily.com.au/2016/06/02/installing-ubiquiti-unifi-controller-5-on-raspberry-pi/)
- [http://www.jeffgeerling.com/blog/2016/how-overclock-microsd-card-reader-on-raspberry-pi-3](http://www.jeffgeerling.com/blog/2016/how-overclock-microsd-card-reader-on-raspberry-pi-3)
- [http://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-microsd-card](http://www.jeffgeerling.com/blogs/jeff-geerling/raspberry-pi-microsd-card)
- [https://jamielinux.com/docs/openssl-certificate-authority/introduction.html](https://jamielinux.com/docs/openssl-certificate-authority/introduction.html)
- [https://dcamero.azurewebsites.net/freeradius-daloradius.html](https://dcamero.azurewebsites.net/freeradius-daloradius.html) ```
-

Using a 32GB Samsung EVO+ microsdhc card.

1. Download the latest raspbian Jessie image here:
  1. [https://www.raspberrypi.org/downloads/raspbian/](https://www.raspberrypi.org/downloads/raspbian/)
2. Get win32diskimager here:
  1.``` [https://sourceforge.net/projects/win32diskimager/](https://sourceforge.net/projects/win32diskimager/) ```
3. Burn the image to the card
4. Boot your pi
5. Start optimizing (optional and you should probably have a heatsink if you want to do this)
  1. Overclock the card reader
    1. sudo bash -c &#39;printf &quot;dtoverlay=sdhost,overclock\_50=100\n&quot; &gt;&gt; /boot/config.txt&#39;
  2. Overclock the pi
    1. sudo nano /boot/config.txt
      1. add these lines:
        1. arm\_freq=1350
        2. over\_voltage=6
  3. reboot the pi
6. Get updates:
  1. Sudo apt-get update
  2. Sudo apt-get upgrade
  3. Wait, could take 10 mins or so
7. make sure firmware updates are applied:
  1. sudo apt-get install rpi-update &amp;&amp; echo Y | sudo rpi-update
8. I prefer to do this all from another workstation over ssh so using putty, superPUTTY, secureCRT or whatever terminal emulator you want, ssh into your pi
  1. ssh pi@&lt;pi IP address&gt;
9. to me, the most important first steps include
  1. setting a ridiculously long root password
    1. sudo passwd root
      1. add your root password
      2. confirm your root password
  2. setting the pi user password to something other than raspberry
    1. sudo passwd
      1. add your user password
      2. confirm your user password
  3. updating openssl to the version from Jessie-backports repository because its usually way more current than the one in debian-stable
10. To do that we add the Jessie backports repo
  1. Sudo nano /etc/apt/sources.list
    1. deb http://ftp.debian.org/debian jessie-backports main
    2. save and exit nano
    3. login as root with the password you created above
  2. add the debian keyrings you&#39;ll need (as root)
    1. wget -O - https://ftp-master.debian.org/keys/archive-key-8.asc | apt-key add -
    2. wget -O - https://ftp-master.debian.org/keys/archive-key-8-security.asc | apt-key add -
    3. apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 8B48AD6246925553
    4. aptitude install debian-keyring debian-archive-keyring
    5. apt-get update to update the package lists
    6. type exit to go back to the normal pi user from root
  3. sudo apt-get –t jessie-backports install openssl
    1. now you&#39;ve got a much more current version of openssl than the one which ships with debian
      1. its not a good idea to compile openssl from source and install it, it will break most everything that uses ssl so ive settled on just installing the backports package
11. Now we&#39;ve got a pile of dependencies to tackle to get Webmin (very optional and I don&#39;t recommend using it), gdebi, UFW, freeRADIUS, and other software installed.
  1. Sudo apt-get install gdebi
    1. Gdebi makes it a lot easier to install packages because it builds dependencies and has them installed
  2. Sudo apt-get install ufw
    1. Install the firewall, and be prepared to have to access the pi locally instead of over the network as you configure rules and break your connectivity a couple times.
    2. I prefer to block everything and allow from a select few local ports for various services as needed, but wait to see whats broken and then unblock afterwards.
    3. Sudo ufw enable
      1. Enables the firewall
    4. Optional SSH allow/deny
      1. This syntax can be used for every different port you need, we are just configuring port 22 right now for ssh
      2. Allow from current computer only
        1. Sudo ufw deny from &lt;your routers ip address&gt; to any port 22
        2. Sudo ufw allow from &lt;your computers ip address&gt; to any port 22
        3. Sudo ufw deny 22
          1. This will give you ssh access from the computer youre currently using to remotely access the pi and no other location can connect via ssh
      3. Allow from the local network your computer is on but not from the internet
        1. Sudo ufw deny from &lt;your routers ip address&gt; to any port 22
        2. sudo ufw allow from &lt;your local lan for example 192.168.1.0/24&gt; to any port 22
        3. sudo ufw deny 22
  3. Find the latest version of webmin and download it (optional, not recommended but can be useful for people who don&#39;t have a ton of familiarity with nix systems)
    1. cd /tmp
    2. wget [https://prdownloads.sourceforge.net/webadmin/webmin\_1.820\_all.deb](https://prdownloads.sourceforge.net/webadmin/webmin_1.820_all.deb)
    3. sudo gdebi webmin\_1.820\_all.deb
  4. restrict webmin access through the firewall:
    1. Optional webmin allow/deny
      1. This syntax can be used for every different port you need, we are just configuring port 10000 right now for webmin
      2. Allow from current computer only
        1. Sudo ufw deny from &lt;your routers ip address&gt; to any port 10000
        2. Sudo ufw allow from &lt;your computers ip address&gt; to any port 10000
        3. Sudo ufw deny 10000
          1. This will give you ssh access from the computer youre currently using to remotely access the pi and no other location can connect via ssh
      3. Allow from the local network your computer is on but not from the internet
        1. Sudo ufw deny from &lt;your routers ip address&gt; to any port 10000
        2. sudo ufw allow from &lt;your local lan for example 192.168.1.0/24&gt; to any port 10000
        3. sudo ufw deny 10000
12. We should probably stop here and talk about SSH hardening and restricted access.  There are a number of good guides out there for disallowing bad ciphers, certificate authentication, hardening, etc… Here&#39;s what I choose to use:
  1. [https://stribika.github.io/2015/01/04/secure-secure-shell.html](https://stribika.github.io/2015/01/04/secure-secure-shell.html)
    1. read through this so you understand what you&#39;re doing, or just copy the relevant configs
  2. using google authenticator for time based one time passwords is a good idea as well.
  3. for google authenticator to work properly you need to make sure your ntp configuration is such that the time for the pi is always close to real time or you&#39;ll get locked out.
13. Google Authenticator configuration:
  1. ADD THIS LATER
14. okay, at this point we&#39;ve gotten the pi configured to the point the PI is safely overclocked (YMMV), SSH access is limited, you can manage it from webmin if you choose, and some dependencies taken care of towards the rest of the install.  What we can do now is start to build freeRADIUS + DaloRADIUS, install our ad-blocker (pi-hole) or continue with general RPi configuration.  I also use Ubiquiti Unifi access points so I install the controller onto a raspberry pi as well.
15. Unifi Configuration:
  1. echo &#39;deb http://www.ubnt.com/downloads/unifi/debian unifi5 ubiquiti&#39; | sudo tee -a /etc/apt/sources.list.d/ubnt.list &gt; /dev/null
  2. sudo apt-key adv --keyserver keyserver.ubuntu.com --recv C0A52C50
  3. sudo apt-get update
  4. sudo apt-get install unifi -y
  5. echo &#39;ENABLE\_MONGODB=no&#39; | sudo tee -a /etc/mongodb.conf &gt; /dev/null
    1. this last part will make sure you don&#39;t have a running mongodb instance youre not using
  6. go to https://&lt;your-pi-address&gt;:8443/manage/wizard
    1. create a ubiquiti account or login to your existing one
    2. adopt and configure your devices, or wait until we&#39;ve got radius configured
16. Install git
  1. we will use github for a few other things so may as well install git
    1. sudo apt-get install git
17. Pi-Hole DNS filtering configuration
  1. curl -L https://install.pi-hole.net | bash
    1. this is the automated install, you can optionally clone the github repo and do it that way as its not generally a good idea to use anything from the web that ends in | bash
  2. after installation there are a few things you can do, most importantly uninstall lighttpd.
    1. sudo apt-get remove lighttpd -y
      1. we will be using apache for other things so its all good to remove lighttpd
18. Install Apache, enable SSL and some other stuff we will need later
  1. sudo apt-get install apache2 -y
  2. sudo apt-get install php5 libapache2-mod-php5 php5-mysql php5-gd php-pear php-db
  3. sudo ln -s /etc/apache2/sites-available/default-ssl.conf /etc/apache2/sites-enabled/
  4. sudo a2enmod ssl
  5. sudo a2enmod rewrite
  6. sudo service apache2 restart
  7. navigate to [https://your-pi-ip-address/admin](http://your-pi-ip-address/admin) to check that pi-hole is functioning correctly
    1. click on whitelist and make sure you can type a domain and whitelist it
    2. click on blacklist and make sure you can type a domain and blacklist it
19. Install MySQL for your freeRADIUS install
  1. sudo apt-get install mysql-server
    1. ignore the root password prompts we will set all that later
  2. sudo mysql\_secure\_installation
    1. this is where we will set up a root password for your mysql and do a bit to secure the installation
      1. set a new root password 32 characters in length, preferably using a random generator
      2. disallow remote access - yes
      3. remove anonymous user --yes
      4. remove test database -yes
20. Now we need to grab the latest 3.1.12 version of freeRADIUS from github and compile it from source.  This can be frustrating, but is easy in the end. Lots of dependencies you may or may not use in this one, but this does work to get it installed easily.
  1. mkdir /home/pi/radius
  2. cd /home/pi/radius
  3. git clone -b v3.1.x --single-branch [https://github.com/FreeRADIUS/freeradius-server.git](https://github.com/FreeRADIUS/freeradius-server.git)
    1. we don&#39;t use the 4.0 branch yet as it&#39;s only in development
    2. the v3.1.x branch is still getting some updates to help functionality
  4. cd freeradius-server/
  5. sudo apt-get -t jessie-backports libssl-dev -y
  6. sudo apt-get install fakeroot build-essential dpkg-dev quilt debhelper libcurl4-openssl-dev libcap-dev libgdbm-dev libiodbc2-dev libjson0-dev libkrb5-dev libldap2-dev libpam0g-dev libpcap-dev libperl-dev libpq-dev libreadline-dev libsasl2-dev libsqlite3-dev libssl-dev libtalloc-dev libwbclient-dev libyubikey-dev libykclient-dev libmemcached-dev libhiredis-dev python-dev samba-dev libkqueue-dev ruby-full apache2 php5 libapache2-mod-php5 php5-mysql php5-gd php-pear php-db libpcre3 libpcre3-dev libc6-dbg libtalloc2-dbg libpcapnav0 libmysqlclient-dev ruby-full snmp snmp-mibs-downloader
  7. sudo apt-get install postfix
    1. this makes a lot of stuff work better by not erroring out when it needs to send a mail to the user or root account
  8. ./configure
    1. this will take a while and when its done you need to read the config.log file to see if there are any missing dependencies
    2. if config.log doesn&#39;t show any unmet dependencies you can see go to the next stop
  9. make
    1. same as with configure, watch the output on the screen for failure and warning messages
    2. if make doesn&#39;t error out you can proceed to the next stop
  10. sudo make install
    1. this will install freeRADIUS 3.1.2 as of the writing of this guide
    2. it will also take 20 mins
21. start freeRADIUS to see if it works
  1. sudo radiusd -X
    1. check to see if it starts all the way
    2. if it does, great we can go configure it for our uses
22. install DaloRADIUS
  1. cd /home/pi/radius
  2. mkdir dalo
  3. cd dalo
  4. git clone [https://github.com/lirantal/daloradius.git](https://github.com/lirantal/daloradius.git)
  5. sudo mkdir /usr/share/daloradius
  6. sudo cp -r daloradius/\* /usr/share/daloradius/
  7. sudo chown -R www-data:www-data /usr/share/daloradius/
  8. we will configure daloradius further later
23. create the sql tables for your radius and daloradius installs
  1. mysql -u root -p
  2. create database raddb;
  3. create user raduser@localhost identified by &quot;CREATE A 32 CHARACTER PASSWORD HERE&quot;;
  4. grant all on raddb.\* to raduser@localhost;
  5. grant super on \*.\* to raduser@localhost;
  6. exit
  7. sudo mysql -u raduser -p
  8. use raddb;
  9. source /usr/local/etc/raddb/mods-config/sql/main/mysql/schema.sql
  10. show tables;
  11. source /usr/share/daloradius/contrib/db/mysql-daloradius.sql
  12. show tables;
  13. exit
24. Now we have to edit the daloradius files to be able to open the database and use it that we configured previously
  1. sudo nano /usr/share/daloradius/library/daloradius
    1. edit these fields:
      1. $configValues[&#39;FREERADIUS\_VERSION&#39;] = &#39;2&#39;;
      2. $configValues[&#39;CONFIG\_DB\_ENGINE&#39;] = &#39;mysqli&#39;;
      3. $configValues[&#39;CONFIG\_DB\_HOST&#39;] = &#39;localhost&#39;;
      4. $configValues[&#39;CONFIG\_DB\_PORT&#39;] = &#39;3306&#39;;
      5. $configValues[&#39;CONFIG\_DB\_USER&#39;] = &#39;raduser&#39;;
      6. $configValues[&#39;CONFIG\_DB\_PASS&#39;] = &#39;YOUR 32 CHARACTER PASSWORD&#39;;
      7. $configValues[&#39;CONFIG\_DB\_NAME&#39;] = &#39;raddb&#39;;
      8. $configValues[&#39;CONFIG\_FILE\_RADIUS\_PROXY&#39;] = &#39;/usr/local/etc/raddb/proxy.conf&#39;;
      9. $configValues[&#39;CONFIG\_PATH\_RADIUS\_DICT&#39;] = &#39;/usr/share/freeradius/freeradius&#39;;
      10. $configValues[&#39;CONFIG\_PATH\_DALO\_VARIABLE\_DATA&#39;] = &#39;/usr/share/daloradius/var&#39;;
      11. $configValues[&#39;CONFIG\_IFACE\_PASSWORD\_HIDDEN&#39;] = &#39;yes&#39;;
  2. sudo nano /etc/apache2/conf-available/dalo.conf
    1. Alias /dalo /usr/share/daloradius/
    2. &lt;Directory /usr/share/daloradius/&gt;
    3.     AuthType Basic
    4.     AuthName &quot;GET OUT IF YOURE NOT AUTHORIZED, THIS CONNECTION IS MONITORED VERY CLOSELY&quot;
    5.   AuthUserFile /etc/apache2/passwd/passwords
    6.          Require valid-user
    7.         #SSLRequireSSL
    8.     DirectoryIndex login.php
    9. &lt;/Directory&gt;
  3. now create a soft link to the conf-enabled folder
    1. sudo ln -s /etc/apache2/conf-available/dalo.conf /etc/apache2/conf-enabled/
  4. we created a protected directory there so we need to go create a user that can access that directory
    1. create a password file
      1. sudo htpasswd -c /etc/apache2/passwd/passwords  &lt;USERNAME&gt;
      2. create and confirm your password for accessing the daloradius directory
    2. add another user
      1. sudo htpasswd /etc/apache2/passwd/passwords &lt;NEW USERNAME&gt;
      2. enter and confirm your password
  5. restart apache2
    1. sudo service apache2 restart
  6. try to login to [https://yourPI-ip-address/dalo](https://yourPI-ip-address/dalo)
    1. enter the user and password you made previously with htpasswd
    2. login to daloradius
      1. username administrator
      2. password radius
    3. change the default daloradius password
      1. navigate to Config
        1. under operator info change the Operator Password
        2. logout and test the new operator password
25. set radiusd to start on boot
  1. sudo nano /etc/init.d/radiusd
  2. copy the file from here: [https://whateverthefileis.com](https://whateverthefileis.com)
    1. chmod a+x radiusd
    2.