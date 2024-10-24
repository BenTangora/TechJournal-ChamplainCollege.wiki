Installing Apache Server and Configuring Firewall
##Process
1. Install Apache
   * Run: dnf install httpd
   * Run: systemctl start httpd
   * Run: systemctl enable httpd
2. Add Apache to Firewall
   * Run: firewall-cmd --permanent --add-service=http
   * Run: firewall-cmd --permanent --add-service=https
   * firewall-cmd --reload
   * firewall-cmd --list-all (Double check it applied)
3. Installing PHP
   * run: dnf install PHP
   * restart network services
4. Editing Files for Apache
   * place files to be used and displayed in the /ver/www/html folder
   * rm <filepath> to remove
   * either touch or echo and > to make a new file