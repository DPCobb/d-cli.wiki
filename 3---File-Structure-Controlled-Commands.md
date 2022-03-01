This method requires a specific file structure but adds significant benefits. Let's take a look at our application entry point file and see what it needs to look like to utilize this method.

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

That's it, this is all we need to use the file structure controlled command method.

## File Structure Explained

This method requires a specific file structure to be followed. Within the ``App`` directory you will need a directory called ``Commands``. This directory is where we will place our commands. 

Let's look at an example, say we pass this command:

```bash
dcli hello-world
```
Our command, in this case, is ``hello-world``. The ``Command_Container`` class will turn this command into ``Hello_World``, if it was just ``hello`` it would be ``Hello``. The ``Command_Container`` will look for a class called ``Default_Handler`` to handle this call. So where does it look for this class? We will place this class in a new directory named ``Hello_World``. The file structure can be seen below.

```
App
├── Commands
│   ├── Hello_World
│   │   └── Default_Handler.php
```
### Default_Handler

In cases where just a single command is passed (``hello-world``) we will automatically call the ``handle`` method of the ``Default_Handler`` class. 

The ``Default_Handler`` class should implement the ``Command_Handler_Interface`` and the basic structure of this file can be seen below.

```php
<?php

namespace App\Commands\Hello;

use App\Interfaces\Command_Handler_Interface;

class Default_Handler implements Command_Handler_Interface
{
    public function handle()
    {
        echo "Hello World";
    }
}
```

## Subcommands

You can add a subcommand by adding another class to a command directory. For example, if we passed the following:

```bash
dcli hello-world name
```
This instructs the application to look for the ``Name`` class within the ``Hello_World`` commands directory. Our new structure would now look like this.

```
App
├── Commands
│   ├── Hello_World
│   │   ├── Default_Handler.php
│   │   ├── Name.php
```
Just like our ``Default_Handler`` class ``Name`` should implement ``Command_Handler_Interface``.

```php
<?php

namespace App\Commands\Hello;

use App\Interfaces\Command_Handler_Interface;

class Name implements Command_Handler_Interface
{
    public function handle()
    {
        echo "Hello, what's your name?";
    }
}
```

Using this structure you can add an unlimited amount of commands and subcommands to your application in a clean and maintainable way.

### Aliases

This is where aliases really can be helpful. Think of our last command ``dcli hello-world name`` we could add an alias to our application entry point like the following to give users a shortcut for this command. These aliases need to be unique and not have conflicts with other commands.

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

// Alias for hello-world name
$app->alias(['name', 'hwn', 'n'], 'App\Commands\Hello_World\Name@handle');

$app->run()
```

In the alias above all three of the passed values will call the ``handle`` method of the ``Name`` class.
