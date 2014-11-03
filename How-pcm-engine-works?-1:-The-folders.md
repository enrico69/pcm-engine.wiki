List of the directories : 
* **config** : contains settings.php, the configuration file of your application
* **controllers** : all your controllers files
* **dbConnectors** : the abstract layer to access your database. One file per kind of DB Engine. Must respect naming convention, and inherit form /engine/engine_DbConnectors. The basic package include only the one to communicate with mySQL using PDO.
* **dbFunctions** : each file is a class containing your methods to access the database. It is a kind of repository of SQL functions. Each file must inherit from engine/engine_DbFunctions
* **engine** : contains the engine's kernel, plus all abstract classes. Obviously, you are free to edit files, but with caution!
* **entities** : contains all the entities, one class per entity
* **modules** : contains all reusables codes, and tierces modules
* **views** : contains all views and templates
* **www** : default public directory