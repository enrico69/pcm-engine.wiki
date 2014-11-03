![pcm-engine diagram](http://www.dynamic-mess.com/Media/Images/pcm-engine-diag.png)

Basic example of a request.

1. User request : www.your-site.com/blog/article-11/
2. The front controller create the environment for the application, then instanciate a singleton : the Application class
3. The engine detects, regarding the configuration, and the chooses the good routing system. It selects the corresponding controller, instanciates it, and launchs it, with the method to call as a parameter.
4. The controllers - usually but not compulsory - inherit from engine/engine_Controllers to get all the stuff needed to makes development and data processing easy.Then, all the processing of the request is done here. If needed, it instanciates some DbFunctions classes to communicate with the databse.
5. The controllers instancies a View class and call the good method to get the template to display
6. The controllers return this template, and the controllers abstract include in to the layout.


 