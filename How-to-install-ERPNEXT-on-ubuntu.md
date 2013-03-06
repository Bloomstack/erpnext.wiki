Since there was no page so i created myself...

You need to have a Ubuntu Box in your hardware this wiki is about that

I have Ubuntu 12.10 running with latest updates 
you can also install erp next with root user and normal admin user using sudo

I am using sudo that means i am an admin and i am not root right (Linux Geeks Must Have Got This!!) Those Of You don't understand follow this link what i am saying [About SUDO](http://linux.about.com/od/commands/l/blcmdl8_sudo.htm)

Before starting run these  `sudo apt-get update` this will get you latest updates 

and then check you have python 2.6+ that means 2.7 will also work cause i have python 2.7 installed in my ubuntu box, and yeah python 3 will not let you install the erp next and now we can install the other important packages 

*You can either install apache and mysql with tasksel its a package manager and lets you install the LAMP (Linux Apache Mysql and Perl) so i suggest you to that 

commands are to install tasksel 
but hey!
somtimes tasksel is pre installed and you can install them when you are installing your ubuntu server but in case you haven't installed it you can go to terminal and start typing this and check if tasksel is there 

`sudo tasksel` if it has a option to install the LAMP select it and install the LAMP package but if it has not do this
`sudo apt-get remove tasksel` to remove the tasksel and to configure again the tasksel

`sudo apt-get update` this will update and do neccesary cleanups

`sudo apt-get install tasksel` when it will be done `sudo tasksel` you will see somthing like this!!![Upscale](http://www.tecnopedia.net/wp-content/uploads/2012/08/tasksel2.jpg)

select LAMP and it will ask you for the Mysql Password don't forget this it will be used when installing erpnext

Now lets go install erp next 

You need these dependencies to install erpnext 

git----`sudo apt-get install git`
 now some python libs has to be installed like 
* python MySQLdb----`sudo apt-get install python-mysqldb`
* pytz ----`sudo apt-get install python-tz`
*jinja2 ----`sudo apt-get install python-jinja2`
* markdown2 and markdown is similar ---`sudo apt-get install python-markdown`
*dateutil ---`sudo apt-get install python-dateutil` 
*termcolor ----for termcolor there is no package which i have found if you have found so send me a  mail about that but there is waorkaround which you can do to install this package 
*download this termcolor package from 
`sudo wget https://pypi.python.org/packages/source/t/termcolor/termcolor-1.1.0.tar.gz`

then use this command to untar this `sudo tar -xzf termcolor-1.1.0.tar.gz`
then cd termcolor/  and run these commands `sudo python setup.py install` it will install the termcolor

* now memcache `sudo apt-get install python-memcache`
* requests `sudo apt-get install python-requests`
now again memcached `sudo apt-get install memcached`

now i suggest you to go to `cd/var/www/`

and run this `sudo wget https://gist.github.com/raw/3817923/badb4ddfda16a77ed763b6740aa5d201686cfd55/install_erpnext.py
`
and `sudo python install_erpnext.py`

this will make your data accessible and writable by erpnext `sudo chown -R www-data:www-data *`

now some crontab `crontab -e`

and then copy this in crontab file `*/3 * * * * cd [PATH TO ERPNEXT INSTALLATION] && python lib/wnf.py --run_scheduler >> /var/log/erpnext-sch.log 2>&1`
`0 */6 * * * cd [PATH TO ERPNEXT INSTALLATION] && python lib/wnf.py --backup >> /var/log/erpnext-backup.log 2>&1`

now go `cd /etc/apache2/sites-available/`

create a new erpnext.conf file using `sudo nano erpnext.conf`

and enter these lines or paste these lines  `isten 8080
NameVirtualHost *:8080
<VirtualHost *:8080>
        ServerName localhost
        DocumentRoot /var/www/public/
        AddHandler cgi-script .cgi .xml .py

        <Directory /var/www/public/>
                # directory specific options
                Options -Indexes +FollowSymLinks +ExecCGI

                # directory's index file
                DirectoryIndex web.py

                # rewrite rule
                RewriteEngine on

                # condition 1:
                # ignore login-page.html, app.html, blank.html, unsupported.html
                RewriteCond %{REQUEST_URI} ^((?!app\.html|blank\.html|unsupported\.html).)*$

                # condition 2: if there are no slashes
                # and file is .html or does not containt a .
                RewriteCond %{REQUEST_URI} ^(?!.+/)((.+\.html)|([^.]+))$

                # rewrite if both of the above conditions are true
                RewriteRule ^(.+)$ web.py?page=$1 [NC,L]

                AllowOverride all
                Order Allow,Deny
                Allow from all
        </Directory>
</VirtualHost>

`

then restart apache by this `sudo service apache2 restart`

then go back to `/var/www` and issue this command `sudo lib/wnf.py --domain localhost:8080` and now i think that's what i did to run the erpnext if you have any issue i will be very glad to help you out 

And you can go to localhost:8080 to access your erpnext using Administrator and admin as the login and password 