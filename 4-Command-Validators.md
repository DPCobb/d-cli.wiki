Command parameters and flags can be validated when using the file structure method of creating applications. To do this we need to make a slight modification to our command classes.

```php
<?php

namespace App\Commands\Hello;

use App\Interfaces\Command_Handler_Interface;

class Default_Handler implements Command_Handler_Interface
{
    /**
     * flags
     *
     * These are the flags allowed to be used with this command
     *
     * @var array
     */
    public array $flags = ['dryRun', 'd'];

    /**
     * parameters
     *
     * The parameters this command accepts
     *
     * @var array
     */
    public array $parameters = ['name'];

    /**
     * required_parameters
     *
     * Any parameters this command requires to be set
     *
     * @var array
     */
    public array $required_parameters = ['name'];

    public function handle()
    {
        echo "Hello World";
    }
}
```
Adding the public arrays ``flags``, ``parameters``, and ``required_parameters`` will tell your application to validate any passed arguments fulfill those instructions. In our example above the ``name`` parameter must be sent and the ``dryRun`` and ``d`` flags are the only allowed flags. Likewise, the ``name`` parameter is the only allowed parameter.

Using this method will cause an error message and an application exit if an unknown flag or parameter is passed or a required parameter is missing.
