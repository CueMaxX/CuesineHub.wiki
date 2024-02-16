# Server setup

## Prerequisites
* Debian 12 with internet connection.
* Logged in with root access

## Installing required packages
1. `sudo apt update`
2. `sudo apt install nginx git mariadb-server wget curl nano ufw software-properties-common dirmngr apt-transport-https gnupg2 ca-certificates lsb-release debian-archive-keyring unzip php-fpm php-cli php-mysql php-mbstring php-xml php-gd -y`

## Getting files onto server
1. Switch to the root webdirectory:<br>
`cd /var/www/html`
2. Clone Github repository there:<br>
sudo git clone https://github.com/CueMaxX/CuesineHub.git

## NGINX
1. Create a new site-configuration for NGINX or just edit the default config:<br>
`sudo vi /etc/nginx/sites-enabled/default`
2. Paste the following lines into the "server {}"-block:<br><br>
    location / {<br>
           try_files $uri $uri/ /index.php?$query_string;<br>
    }

    \# Pass PHP Scripts To FastCGI Server<br>
    location ~ \\.php$ {<br>
           fastcgi_split_path_info ^(.+\.php)(/.+)$;<br>
           fastcgi_pass unix:/run/php/php8.2-fpm.sock; \#depends on PHP versions<br>
           fastcgi_index index.php;<br>
           fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;<br>
           include fastcgi_params;<br>
    }

## MariaDB
1. Make sure to e.g. set a root password for MariaDB by running:
`sudo mariadb-secure-installation` <br>
2. Afterwards, log in to the MariaDB CLI by running:
`sudo mariadb` <br>
3. To create a new database, type in:<br>
CREATE DATABASE \`recipe\`;
4. A new table containing all recipes will be created when you enter:<br>
CREATE TABLE \`recipe\`.\`all\` (<br>
      \`id\` INT(100) NOT NULL AUTO_INCREMENT,<br>
      \`title\` VARCHAR(100) NOT NULL,<br>
      \`steps\` TEXT NOT NULL,<br>
      \`ingredients\` VARCHAR(2048) NOT NULL,<br>
      \`difficulty\` Int(1) NOT NULL,<br>
      \`picture\` VARCHAR(100),<br>
      \`notes\` TEXT,<br>
      \`time_minutes\` Int(2) NOT NULL,<br>
      \`portions\` Int(2) NOT NULL,<br>
      \`tags\` VARCHAR(1024),<br>
      PRIMARY KEY  (\`id\`)<br>
);<br>
5. Next, you can create a new user and attach a password to the user. IMPORTANT: Those credentials need to match with the data in config.php<br>
CREATE USER \'webuser\' IDENTIFIED BY \'gJsUGYAy3W7peM\';
6. Grant access to the user<br>
     6.1. Read-only access for demo-purposes:<br>
        GRANT SELECT ON recipe.all TO \'webuser\';<br>
     6.2. Allow write access (required to make add, edit and delete work!)<br>
        GRANT ALL PRIVILEGES ON recipe.all TO \'webuser\';
7. Applying privileges:<br>
FLUSH PRIVILEGES;