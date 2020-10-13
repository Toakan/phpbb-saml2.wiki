For setting up a Subdomain:

```apacheconfig
<VirtualHost *:80>
  ServerName phpbb3.localhost
  DocumentRoot /var/www/phpbb3
  Options Indexes FollowSymLinks

  SetEnv SIMPLESAMLPHP_CONFIG_DIR /var/www/phpbb3/simplesaml/config

  Alias /simplesaml /var/www/phpbb3/simplesaml/www

  <Directory "/var/www/phpbb3/">
    AllowOverride All
    Require all granted
  </Directory>

</VirtualHost>
```


For setting up a redirected subdirectory:
```apacheconfig
Alias /simplesaml "C:/inetpub/wwwroot/phpbb/simplesaml/www"

<Directory "C:\inetpub\wwwroot\phpbb\simplesaml">
    AllowOverride All
	Options all
	Require ip 10.143.0.0/255.255.0.0
</Directory>
```