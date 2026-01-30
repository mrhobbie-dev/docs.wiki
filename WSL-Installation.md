# Installing WSL
### 1️⃣ Enable WSL (easiest method - Windows 10 version 2004+ or Windows 11)

_Open PowerShell or Command Prompt as Administrator and run:_

`wsl --install`

* This installs WSL2 and Ubuntu by default. 
* Restart your computer when prompted.

### 2️⃣ Set up your Linux user
After restart, Ubuntu will launch automatically. Create a username and password (this is separate from your Windows login).

### 3️⃣ Update your Linux system

* sudo apt update
* sudo apt upgrade -y
## Installing the LAMP Stack

### 1️⃣Install Apache

* sudo apt install apache2 -y

_Start Apache and enable it to run on boot:_

* sudo service apache2 start

_Test it by opening a browser and going to http://localhost - you should see the Apache default page._

### 2️⃣ MySQL

* sudo apt install mysql-server -y

_Start MySQL:_

* sudo service mysql start
Secure your installation (optional but recommended):

bash
sudo mysql_secure_installation
3. Install PHP

bash
sudo apt install php libapache2-mod-php php-mysql -y
Install common PHP extensions you might need:

bash
sudo apt install php-cli php-curl php-gd php-mbstring php-xml php-zip -y
4. Restart Apache to load PHP

bash
sudo service apache2 restart
5. Test PHP
Create a test file:

bash
sudo nano /var/www/html/info.php
Add this content:

php
<?php phpinfo();?>
Save (Ctrl+X, then Y, then Enter) and visit http://localhost/info.php in your browser.
Important WSL Notes
File location: Your web files go in /var/www/html/. To access this from Windows Explorer, type \\wsl$\Ubuntu\var\www\html in the address bar.
Starting services: Unlike Windows, services don't auto-start in WSL. You'll need to start them each time you open WSL:

bash
sudo service apache2 startsudo service mysql start
VS Code integration: Install the "WSL" extension in VS Code, then you can open folders directly from WSL with code .
Let me know if you run into any issues!