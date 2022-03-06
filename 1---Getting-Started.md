After creating a project directory locally and ensuring you have Composer installed and at least PHP 7.4 you are ready to create a new project.

```bash
composer create-project danc0/dcli myapp
```
The command above will create a new copy of this project in the myapp directory.

## First things First

Once the project is created you will need to either rename the ``src/dcli`` file or create a new file. This is the entry into your application and will be called from the command line so make sure it is executable. Optionally, you can create a symbolic link to this file or add the project to your path so you can call the file without using ``./dcli``.

Once you have at least created/renamed this file and made it executable you can start setting up your project.

You will also need to create your ``config.ini`` file to pass into ``Config``.

## Basic Application File

```php
#!/usr/bin/php
<?php

// This makes sure we are only being called from the CLI
if (php_sapi_name() !== 'cli') {
    exit;
}

// Require the autoload file
require_once __DIR__ . "/vendor/autoload.php";

// The core DCLI files we need
use App\Core\Application;
use App\Core\Config;
use App\Core\Command_Container;

// Get any user set config values
$config = Config::load(__DIR__ . "/App/config.ini")->get();
$command_container = new Command_Container($config, $argv);

$app = Application::load($command_container);

$app->run()
```

This file is the entry point and the example above is the basic requirements for this file, if using the file-based structure we go over later this is all you will need for this file.

The ``#!/usr/bin/php`` line may need to be changed if your installation of PHP is in a different location.
