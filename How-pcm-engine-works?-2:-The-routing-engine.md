Pcm-engine offers 3 ways to manage your url system. You have to select one in you configuration file.

1. The first one is the _direct method_. The url is composed by the site URL + the controllers name and the method name (if this name is different from _index_).
Example : www.my-site.com/controller/method will call the methode 'method' of the controller "controller"
or www.my-site.com/controllers/ will call the method "index" of the controller 'controllers'.

2. The static method is also very simple : the engine is going to search for a matching URI in the file modules/modules_Routes/modules_Routes.xml. Here you have, for each route, to present the contollers, method names, the complete URI, and if the route accept GET parameters in the URI.

3. The personnel method. The file modules/modulesMyRoutes.class.php has to be edited. You can do whatever you want, you just need to return and array containing the controller's name and the method's name.