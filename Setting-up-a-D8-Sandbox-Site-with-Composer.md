## Initial composer command

```
composer create-project drupal-composer/drupal-project:8.x-dev discovering_drupal_sandbox --stability dev --no-interaction
```

No need to run composer install or update

## Setup Vhost

**Jims setup notes.**  

I'm running Nginx.  Apache puts config elsewhere.

```
nano /usr/local/etc/httpd/extra/httpd-vhosts.conf
```

Edit the vhost file.  Remember to replace my user name with yours.   

```
<VirtualHost *:80>
    DocumentRoot "/Users/skowyra/Sites/discovering_drupal_sandbox/web"
    ServerName discovering-drupal.test
</VirtualHost>
```

Add the new site to your local hosts file  

```
sudo nano /etc/hosts
```

Add  
```
127.0.0.1     discovering-drupal.test
```

Restart the web server

```
sudo apachectl restart
```

## Configure Drupal

Go to 

```
http://discovering-drupal.test
```

Configure to taste.

## Add modules

```
cd ~/Sites/discovering_drupal_sandbox  
composer require drupal/module_filter drupal/admin_toolbar
```

**Enable Modules**

```
cd web  
drush en -y module_filter admin_toolbar
```