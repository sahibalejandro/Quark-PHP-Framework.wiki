Installation is very easy, just download the zip file and uncompress into your project directory, so you will have the following directory architecture:

    your_project/
        application/
        system/
        index.php
        .htaccess
        web.config

After decompressing the zip, you need copy the *system/config/config.php* file to *application/config/config.php*, this will be your project's configuration file.  
Also you can copy only the *$config[...]* variables you need instead copy the entire file, all variables not defined in your *application/config/config.php* file will be taken from the original *system/config/config.php* file, so you don't have to worry if new directives are added in future versions of the framework.

*To know more about configuration file read the [configuration](configuration/) documentation.*

**Next step** is create your first/main controller, which always need be named as *HomeController.php*, then just create the file and save it into *application/controllers/*, where all of your controllers will live in armony.

And that's it! Now is time to read the [controllers](controllers/) documentation to start creating your awesome web site/app.