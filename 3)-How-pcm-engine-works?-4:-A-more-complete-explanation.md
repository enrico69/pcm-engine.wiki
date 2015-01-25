## Global :

![](http://www.dynamic-mess.com/Media/Images/pcm-global.jpg)

This full global diagram (figure 1) show us the architecture and the different types of components
of pcm-engine. The direction of the arrow shows the direction of the data flow for the link between components.
Note that the weight of the link doesn't matter, it is just for display purpose.

The coloured components are the "vitals" ones, those required to make the engine to work.
All the others are used for extra-features (but may be required by the kernel).

The numbers below the names represent the quantity of instances of the class. 
For instance :
* class Application (1) : only one instance (singleton)
* class Shortcuts (1,n) : A least one instance, no maximum

##  MVC:

![](http://www.dynamic-mess.com/Media/Images/pcm-mvc.jpg)

 Pcm-engine is a three-tiers architecture-pattern application. In its normal use, a layer
 can only communicate with the adjacent ones (figure 2). However, we could consider it is possible for the View 
 to communicate (only to read, to keep best-practices !) with the model.
 For instance : In a blog, the sidebar is managed in the View class for you main layout. Instead to 
 generate it each time by yourself in the controller, the View class could do it. But use it with care... A best practice should be to manage it in the controller abstract.

## Components
 
 The different layers of the engine have many components (excepted for the controller) :
 * The view has a class, managing templates. For instance, if you have an import functionality in your application, you will have 3 templates : the form, the result and one for a possible error. So the class _Import _will manage these three templates.
 It is a good practice to keep your code clean and make maintenance easier.
 * The model has 3 components : the entity (no need to describe what it is), the dbFunctions, which is a class containing a list of request to the database. For example, in a blog, a list of special request to filter posts, to delete one, etc...
 And finally, the DbConnectors, is a kind of abstraction layer : it is an intermediary components between the DbFunctions and the database driver. The user has, normally, nothing to do with it.
 
 
 ## Creating your own DbConnectors
 
If Pcm-engine has been designed only with a PDO-MySQL dbConnector, it is also designed to enable developpers to create their own DbConnectors. In this situation, the developper has to create the corresponding files in the _DbConnectors _ folder and also to respect the naming convention. Note that this new connector must inherit from the corresponding abstract class in the engine directory. Check _DbConnectors_PDO.class.php_ for an example.

![](http://www.dynamic-mess.com/Media/Images/pcm-model.jpg)