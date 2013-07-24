### ERPNext Installer (Beta)

Install ERPNext in one command!

1. Switch to root user using `sudo su`
1. create a folder where you want to install erpnext
1. go to the new folder
1. `wget https://raw.github.com/webnotes/erpnext/master/install_erpnext.py`
1. `python install_erpnext.py`

> If you are installing on your server for deployment, remember to change Administrator's password!

> If you get stuck, post your questions at [ERPNext Developer Forum](https://groups.google.com/forum/#!forum/erpnext-developer-forum)

> [Troubleshooting SELinux](http://www.crypt.gen.nz/selinux/disable_selinux.html)

--

> [Server Setup Tips](http://plusbryan.com/my-first-5-minutes-on-a-server-or-essential-security-for-linux-servers)

> [MySQL configuration file - my.cnf](MySQL-configuration-file)

> [Some Useful Aliases](Some-Useful-Aliases)

---
### Upgrade / run latest patches

1. Backup your database!
1. go to Setup > Update This Application [under Update Manager]
1. click on 'Get Latest Updates'

> [Restoring from ERPNext backup](Restoring-From-ERPNext-Backup)