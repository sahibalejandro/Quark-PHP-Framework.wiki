The URL is the key to start the QuarkPHP engine, you need to learn how URLs are treated by the framework in order to know what controllers you need and what methods need your controllers.

_Note: The examples listed below are in **Friendly URL** mode, to know more about Friendly URLs please read the [Friendly URLs](Friendly-URLs/) section._

A basic URL is formed by the following parts:

    http://yourhost.com/<controller>/<method>/<argument1>/<argument2>/<argumentN>

Where:
 * `controller` The name of the controller class to instantiate (or `home` if not defined in the URL), all in lowercase and words separated by hypens.
 * `method` The `controller`'s method name to call (or `index` if not defined in the URL), all in lowercase and words separated by hypens.
 * `argument1`, `argument2`, `argument...` Optional values passed as arguments to the controller's method called, the number of arguments is up to you. The arguments are passed in the order they are defined.

Multilingual
------------

If your project is a multilingual website and `$config['lang_on_subdomain']` is `false` then the URL follows this pattern:

    http://yourhost.com/<language_prefix>/<controller>/<method>/<argument1>/<argument2>/<argumentN>

Or if `$config['lang_on_subdomain']` is `true` then the URL follows this pattern:

    http://<language_prefix>.yourhost.com/<controller>/<method>/<argument1>/<argument2>/<argumentN>

Where:
 * `language_prefix`: Is the language prefix to use in the requested page, or the default language prefix if not defined in the URL.  
The **default** language prefix **is the first element** in your `$config['langs']` array in your configuration file.