
ubuntu-16.04.3-server-amd64.iso

sudo apt-get install apache2 php libapache2-mod-php php7.0-curl php7.0-zip git vim

cd /var/www

sudo mkdir sonweb

sudo cd sonweb

sudo git clone https://github.com/reloxx13/SonWEB.git .

cd /etc/apache2/sites-available

sudo vim sonweb.conf

press i (insert Mode)
Enter:

    > <VirtualHost *:9999>   
    >         ServerName sonweb   
    >         ServerAdmin webmaster@localhost   
    >         DocumentRoot /var/www/sonweb/   
    >         <Directory /var/www/sonweb/>   
    >                 Options Indexes FollowSymLinks MultiViews   
    >                 AllowOverride All
    >                 Order allow,deny   
    >                 allow from all   
    >         </Directory>   
    >         ErrorLog /var/log/apache2/error.log   
    >         LogLevel warn   
    >         CustomLog /var/log/apache2/access.log combined   
    >         ServerSignature On   
    > </VirtualHost>   

Hit ESC (quit insert mode)

tip   
:wq  (write&quit vim)

cd ../

sudo vim ports.conf

press insert

enter after Listen 80   
Listen 9999   

Hit ESC

tip   
:wq   
enter   


sudo a2ensite sonweb

sudo a2enmod rewrite

sudo service apache2 reload


#disable cache for php files   
sudo rm /etc/php/7.0/mods-available/10-opcache.ini

sudo service apache2 restart


cd /var/www/sonweb/   
sudo chown www-data:www-data * -R   
sudo chmod 777 tmp   
sudo chmod 777 data   
