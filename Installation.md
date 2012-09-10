Installation is very easy, just download the zip file and uncompress into your project directory, so you will have the following directory architecture:

    your_project/
        application/
        system/
        index.php
        .htaccess
        web.config

After uncompressing the zip, you will need to copy the **system/config/config.php** file to **application/config/config.php**, this will be your project's configuration file.  
Also you can copy only the configuration directives you need instead copy the entire file, the directives missing in your config.php will be taken from the original config.php file, so you don't have to worry if new directives are added in future versions of the framework.