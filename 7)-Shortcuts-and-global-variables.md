All the data you can see in your in your configuration file are accesible from:
* The views and their templates
* The controllers
* the dbFunctions
 
>$this->Shortcuts->foo();

One method is particularly interesting : _getPersoParams($key)_.
You can add your own informations in the configuration file, and access them with this method.