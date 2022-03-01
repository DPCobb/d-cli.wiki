## Adding Our First Commands

Let's take a look at our existing application file.

```php
#!/usr/bin/php
<?php

if (php_sapi_name() !== 'cli') {
    exit;
}

require_once __DIR__ . "/vendor/autoload.php";

use App\Core\Application;
use App\Core\Config;
use App\Core\Command_Container;

// Get any user set config values
$config = Config::load(__DIR__ . "/App/config.ini")->get();
$command_container = new Command_Container($config, $argv);

$app = Application::load($command_container);

$app->run()
```
For now, we will add our commands to this file, which is the most basic style you can use to build an application.

To add a command we will use the ``$app->set`` method and add it before the ``$app->run()`` call.

```php
#!/usr/bin/php
<?php

if (php_sapi_name() !== 'cli') {
    exit;
}

require_once __DIR__ . "/vendor/autoload.php";

use App\Core\Application;
use App\Core\Config;
use App\Core\Command_Container;

// Get any user set config values
$config = Config::load(__DIR__ . "/App/config.ini")->get();
$command_container = new Command_Container($config, $argv);

$app = Application::load($command_container);

// Add our first command!
$app->set('hello-world', function() {
    echo "Hello World";
});

$app->run()
```

Try running ``./dcli hello-world`` in the command line and you should see "Hello World" echoed back.