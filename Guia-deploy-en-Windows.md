1. Bajar e instalar:
	 - [Visual C++ Redistributable for Visual Studio 2012 Update 4 (32 o 64bit)](http://www.microsoft.com/en-us/download/details.aspx?id=30679)

2. Bajar e instalar:
	- [Wamp (32 o 64 bit)](http://www.wampserver.com/en/)

3. Bajar uno de los 2 segun sea 32 o 64 bit:
	- [Zend OPcache 7.0.3 for PHP 5.5 vc11 (32 bit)](http://dev.freshsite.pl/nc/php-accelerators/zend-opcache/download/zend-opcache-703-for-php-55-vc11.html)
	- [Zend OPcache 7.0.3 for PHP 5.5 vc11 x64 (64 bit)](http://dev.freshsite.pl/nc/php-accelerators/zend-opcache/download/zend-opcache-703-for-php-55-vc11-x64.html)

4. Bajar el archivo auxiliar del repo:
	- [archivos_extra.zip] (https://github.com/nlattessi/boletin-electronico/blob/master/extra/archivos_extra.zip)

5. Copiar el ***dll*** del zip adjunto en la carpeta:
	- `{donde_se_instalo_wamp}\bin\php\php5.5.12\zend_ext`
	- con el nombre ***php_opcache.dll***

6. Copiar el archivo ***php.ini*** del zip adjunto en estas 2 carpetas:
	- `{donde_se_instalo_wamp}\bin\php\php5.5.12`
	- `{donde_se_instalo_wamp}\bin\apache\apache2.4.9\bin`

7. Crear la base ***boletin_electronico*** desde el ***phpmyadmin***
	- [http://localhost/phpmyadmin/](http://localhost/phpmyadmin/)

8. Instalar ***git***
	- [http://git-scm.com/download/win](http://git-scm.com/download/win)

9. Bajarse el proyecto de ***Github*** en la carpeta:
	- `{donde_se_instalo_wamp}/www`
	- **Ejecutar:** `git clone https://github.com/nlattessi/boletin-electronico.git`

10. Instalar ***composer*** (y aceptar que sume el binario al ***PATH***)
	- [https://getcomposer.org/Composer-Setup.exe](https://getcomposer.org/Composer-Setup.exe)

11. Ir a la carpeta del proyecto y ejecutar el update del ***composer***:
	- **En:** `{donde_se_instalo_wamp}/www/boletin-electronico`
	- **Ejecutar:** `composer update`
	- Cuando pida parametros (***"Some parameters are missing. Please provide them."***) completar segun el anexo ***Anexo 3: Datos Mysql***

12. Validar la instalacion
	- ***Ir a:*** [http://localhost/boletin-electronico/web/config.php](http://localhost/boletin-electronico/web/config.php)
		- ver que diga ***"Your configuration looks good to run Symfony."***
	- **Ir a:** [http://localhost/boletin-electronico/web/app_dev.php/_configurator/step/0](http://localhost/boletin-electronico/web/app_dev.php/_configurator/step/0)
		- Ver que esten los parametros tal cual seteamos en el punto 10.

####**Anexo 1: opcional**
- Agregar al ***PATH*** de windows la ruta a ***php*** y ***mysql*** para usarlos desde el ***cmd***:
	- `{donde_se_instalo_wamp}\bin\php\php5.5.12;{donde_se_instalo_wamp}\bin\mysql\mysql5.6.17\bin`
	- **Ejemplo en mi caso:** `C:\wamp\bin\php\php5.5.12;C:\wamp\bin\mysql\mysql5.6.17\bin`

####**Anexo 2: opcional2**
- Copiar ***symphony.phar*** a la carpeta: `{donde_se_instalo_wamp}\www`

####**Anexo 3: Datos Mysql:**
- database_driver = **pdo_mysql**
- database_host = **127.0.0.1**
- database_port = **3306**
- databse_name = **boletin_electronico**
- database_user = **root**
- database_password = (que quede ***vacio***, darle ***enter***)
- mailer_transport = (que quede ***vacio***, darle ***enter***)
- mailer_host = (que quede ***vacio***, darle ***enter***)
- mailer_user = (que quede ***vacio***, darle ***enter***)
- mailer_password = (que quede ***vacio***, darle ***enter***)
- locale = (que quede ***vacio***, darle ***enter***)
- secret = (que quede ***vacio***, darle ***enter***)