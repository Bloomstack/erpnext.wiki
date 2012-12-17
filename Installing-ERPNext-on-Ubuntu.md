Following instructions are Ubuntu distribution specific, tested on Ubuntu 10.04 LTS, Ubuntu 12.04 LTS may work on other versions as well as Debian based systems.

Following instructions are tested on freshly installed systems without any additional software such as web server, mail server etc.

On Production environment users are requested to use strong password for MySQL Server and Database, We strongly suggest to use strong password.

Note:

* user input is indicated using (-->)
* a comment is indicated using (#)

```
sudo apt-get install vim

sudo apt-get install git

sudo apt-get install apache2

sudo apt-get install mysql-server
--> root password: erpnext

mysql_secure_installation
--> as root user or doing sudo

sudo apt-get install libmysqlclient-dev

sudo apt-get install python-dev
sudo apt-get install python-mysqldb

sudo apt-get install python-setuptools
sudo easy_install pip
sudo pip install pytz
sudo pip install --upgrade python-dateutil
sudo pip install jinja2
sudo pip install markdown2
sudo pip install termcolor

cd /var/www

wget https://raw.github.com/gist/3817923/94eb18db9f8f882ffefe4e0aefca0b8c28e9aca0/install_erpnext.py

sudo python install_erpnext.py
--> MySQL Root user's Password: erpnext
--> New ERPNext Database Name: erpnext
--> New ERPNext Database's Password: erpnext

cd /var/www
sudo chown -R www-data:www-data *

# to enable rewrite engine for apache
sudo a2enmod rewrite

sudo vim /etc/apache2/httpd.conf
# content of httpd.conf
SetEnv PYTHON_EGG_CACHE /var/tmp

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

Start Mozilla Firefox and go to: http://localhost:8080 or your servers static IP or Domain Name pointing to your server. (e.g. http://yourip:8080 or http://yourdomain.ext:8080)