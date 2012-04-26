Note:

You will need some linux background to be able to install this on your system.

These are high-level instructions and by no means cover every installation issue.

### Pre-requisites:

* any unix based os
* python 2.6+ (python 3+ not supported)
* apache
* mysql 5+
* git
* python MySQLdb
* pytz
* jinja2
* markdown2
* dateutil

### Steps: (replace contents written like {something} with appropriate data)

1. go to a folder where you want to install erpnext. (This folder should be accessible to apache)
1. `git clone git@github.com:webnotes/erpnext.git`
1. go to erpnext folder
1. `git clone git@github.com:webnotes/wnframework.git lib`
1. `mkdir logs`
1. `touch ./logs/error_log.txt`
1. go to ./lib/py/webnotes
1. `copy defs_template.py defs.py`
1. edit defs.py (make sure that you write full paths. see example below.)
1. go back to erpnext folder
1. `gunzip ./data/master.sql.gz`
1. ensure mysql service is running
1. `./wnf.py --install {mysql_root_password} {new_db_name} data/master.sql`
1. `./wnf.py -d {new_db_name} --sync_with_gateway 0` (This step will get deprecated very soon)
1. `./wnf.py -d {new_db_name} -l` (Runs the latest patches on the database)
1. edit apache configuration file (or create an erpnext.conf file. see example below)
1. restart apache service
1. start your browser and go to localhost/erpnext
1. login as user: Administrator and password: admin


### What to write in defs.py?

	## paths should be accessible by apache
	## these are minimum settings required to get you started

	default_db_name = '{new_db_name}'
	db_password = '{mysql_root_password}'
	files_path = '{full path to a folder where attachments should be saved}'
	modules_path = '{full path to erpnext}/erpnext/'
	log_file_name = '{full path to erpnext}/logs/error_log.txt'

### What to write in apache configuration file?

	<VirtualHost *:80>
		ServerName *
		DocumentRoot {full path to erpnext folder}/
		AddHandler cgi-script .cgi .xml
		Options -Indexes +FollowSymLinks +ExecCGI
		RewriteEngine on
		RewriteRule \.py - [F]
		## uncomment below lines if required
		#Order allow,deny
		#Allow from all
		DirectoryIndex index.html index.cgi
	</VirtualHost>

> Attributions:
> [Thanks to Sudev KK for contributing to the setup steps.](http://groups.google.com/group/wnframework/msg/c31548973484094b)