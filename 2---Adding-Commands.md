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

## Introducing Classes

The next way we can add commands is by passing a ``string`` reference to the location of a class and the method to call in that class. This style is useful if you maybe have a few commands that will not work well in an anonymous function but do not need the full file structure.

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

// Add a command by reference to class@method
$app->set('foo', 'App\Commands\Foo@bar');

$app->run()
```

The example above would call the method ``bar`` in the ``App\Commands\Foo`` class. This same format is used for aliases.

### Command Aliases

Aliases are used to alias a command. This is really useful to add shortcuts to subcommands, which we will cover later. Still, we can make use of aliases in our current structure.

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

// Add a command by reference to class@method
$app->set('foo', 'App\Commands\Foo@bar');

// Add an Alias
$app->alias(['f'], 'App\Commands\Foo@bar');

$app->run()
```

In our addition above the same method will be called if we use the command ``f`` instead of ``foo``.

## File Structure Controlled Commands

Commands can be created by following a specific file structure. This keeps the application entry point file the cleanest, allows for testing, and introduces subcommands.
