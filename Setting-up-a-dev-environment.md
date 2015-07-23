# General
Clone the project from GitHub:
```
$ git clone git@github.com:kairet/kairet-cms.git
```

Generate composer files and get dependencies:
```
$ cd kairet-cms
$ composer install
```

# IDE-Setup
## PhpStorm
### Importing the project
1. Open PhpStorm
1. Select `Create New Project from Existing Files`
1. Select a Webserver-configuration for this project suitable for your local setup
1. Browse to the project folder you cloned and mark it as `Project Root` and click `Finish`
1. If PhpStorm finds PSR-0 namespace roots you can let it configure them automatically

### Source-Mirroring
If you use a local webserver in a different location from your sources you might want to configure automatic mirroring under `Tools -> Deployment -> Configuration` and `Tools -> Deployment -> Options`. If you enable `Delete target items when source ones do not exist` be sure to add `Config.php` to the ignored items at the top.

### Code-Style-Helper
To assist with complying to PSR-2 you can set the PhpStorm-Autoformatter to that profile and enable Php-Code-Sniffer-Validation.

1. Autoformatter (`Ctrl(+Shift)+Alt+L`)
  1. Press `Ctrl+Alt+S`
  1. Select `Editor -> Code Style -> PHP`
  1. Press `Set from...` in the top right and select `Predefined Style -> PSR1/PSR2`
1. CodeSniffer
  1. Press `Ctrl+Alt+S`
  1. Select `Editor -> Code Style -> Inspections`
  1. Enable `PHP -> PHP CodeSniffer validation` by hitting the checkbox next to it
  1. Select Coding standard PSR2 in the bottom right

If there is no PSR2-item to be selected or there is no CodeSniffer inspection be sure it is correctly configured under `Languages & Frameworks -> PHP -> Code Sniffer` and that the profiles are up to date and it is installed correctly (`pear install PHP_CodeSniffer`).

# Server-Setup
To run the application you will have to set up a configuration file, just copy the template one `Config.template.php` and rename it to `Config.php` and change the parameters inside.
```
$ cp Config.template.php Config.php
$ vim Config.php
```

# DB-Setup
You will also need to create a local database that KCMS connects to. Chose any of the supported ones (recommended MySQL) and adjust the config file accordingly. Create a new database named `kcms` and execute the following command in the application root to set the schema:
```
$ vendor\bin\doctrine orm:schema-tool:create
```

# Done
You can now use the application by navigating to `http://localhost/my/path/kairet-cms/app/public` (might want to set your web root to this path).