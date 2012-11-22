Note:

1. You will need some linux background to be able to install this on your system.
1. These are high-level instructions and by no means cover every installation issue.

### Pre-requisites:

* any unix based os
* python 2.6+ (python 3+ not supported)
* apache
* mysql 5+
* git
* python libraries:
    * python MySQLdb
    * pytz
    * jinja2
    * markdown2
    * dateutil
    * termcolor
    * python-memcached
* memcached

## Fresh Installation

### Steps: [using terminal]

1. ensure mysql service is running
1. create a folder where you want to install erpnext
1. go to the new folder
1. `wget https://raw.github.com/gist/3817923/94eb18db9f8f882ffefe4e0aefca0b8c28e9aca0/install_erpnext.py`
1. `python install_erpnext.py`
1. check your apache/httpd user and group. Most often it is either `apache` or `_www`. This can be found in its conf file.
1. run `chown -R apache:apache *` or `chown -R _www:_www *`. This will make the erpnext folder accessible to apache webserver.
1. edit apache configuration file (or create an erpnext.conf file and include it in apache conf. see example below)
1. restart apache service
1. setup cron using `crontab -e` and enter the following and then save it:
```
*/3 * * * * cd [PATH TO ERPNEXT INSTALLATION] && python lib/wnf.py --run_scheduler >> /var/log/erpnext-sch.log 2>&1
```
1. go to erpnext folder and run `lib/wnf.py --domain localhost:8080`
1. start your browser and go to http://localhost:8080
1. login as user: Administrator and password: admin

> If you are installing on your server for deployment, remember to change Administrator's password!

### What to write in apache configuration file? 

```
	Listen 8080
	NameVirtualHost *:8080
	<VirtualHost *:8080>
		ServerName localhost
		DocumentRoot [PATH TO ERPNEXT INSTALLATION]/public/
		AddHandler cgi-script .cgi .xml .py

		<Directory [PATH TO ERPNEXT INSTALLATION]/public/>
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
```

**Settings for Mac:** [apache.conf settings for Mac OS](Apache-HTTP-Settings-for-Mac-OS)

## Upgrade

1. Backup your database!
1. rename your existing erpnext install folder. (If it was installed at `/var/www/erpnext`, rename it using `mv /var/www/erpnext /var/www/erpnext-old`)
1. create a new erpnext install folder with the same name as the old one. (`mkdir /var/www/erpnext`)
1. go to this folder i.e. `cd /var/www/erpnext`
1. `git clone git://github.com/webnotes/wnframework.git lib`
1. `git clone git://github.com/webnotes/erpnext.git app`
1. `mkdir public`
1. `mkdir public/files`
1. `mkdir public/backups`
1. copy the following files from the old folder to the new one:
    * conf.py -- `mv /var/www/erpnext-old/conf.py /var/www/erpnext/conf.py`
    * all files in the files folder to public/files/ in the new folder -- `mv /var/www/erpnext-old/public/files/* /var/www/erpnext/public/files/*`
    * all files in the backups folder to public/backups/ in the new folder -- `mv /var/www/erpnext-old/public/backups/* /var/www/erpnext/public/backups/*`
1. edit the conf.py file, make the following modifications and save it:
    * `files_path = 'public/files'`
    * `backup_path = 'public/backups'`
    * `log_file_name = 'logs/error_log.txt'`
1. make sure that the apache config file matches with the one in the example above
1. change owner of all files to apache user and group
1. restart apache
1. go to erpnext folder i.e. `/var/www/erpnext`
1. run `lib/wnf.py --update origin master`
1. `lib/wnf.py --build_web_cache`
1. install memcached -- `sudo apt-get install memcached` or `sudo yum install memcached`
1. `sudo pip install python-memcached`

#### An explanation of these roundabout upgrade steps

1. The original structure folder structures was:
    * folder -- erpnext git repository
        * erpnext
            * modules like accounts, selling, buying etc.
        * lib -- wnframework git repository
        * public
1. The new folder structure is:
    * folder -- not a part of erpnext git repository
        * app -- erpnext git repository
            * modules like accounts, selling, buying etc.
        * lib -- wnframework git repository
        * public

Instead of shifting these folders back and forth, it is more convenient to setup a new erpnext install and just move the data and conf file to the new installation folder. Hence, the roundabout upgrade instructions.

> Looking for a one click installer? Help us build one.