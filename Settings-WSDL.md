# Settings WSDL

## run the commands :

Install soap php module :

`sudo apt-get install php5.6-soap`

info de soap :

`php -i | grep -i soap`

`apt-cache search php | grep -i soap`

enable soap in php.ini :

`cd /etc/php/5.6/apache2`

`sudo nano php.ini`

or use `sudo gedit php.ini` 

you see this :

`;extension=php_soap.dll`

change for this :

`extension=php_soap.dll`

and save an restart apache service

`sudo service apache2 restart`

and see your info.php and you can see soap enable

and see this in your browser
