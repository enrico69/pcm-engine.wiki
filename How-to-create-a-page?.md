How to create a page ?
You just have to :
-	Create a controller, respecting this standard : controllers_Foo.class.php
-	Add at least one method inside, eg : bar.

If you want te enjoy the methods given by the engine, you have to make your controller inherit from the controller abstract :

>class controllers_Foo.class.php extends engine_Controllers_Abstract{
>	
>	protected function index(){
>	
>	}
>	
>	protected function bar(){
>	
>	}
>
>}

With the basic and stantard route system,
The method index will be accessible with this url : www.my-site.com/foo/.
The method bar will be accessible with this url : www.my-site.com/foo/bar/.
The third level will be ignored,eg :
www.my-site.com/foo/bar/me/ will display the page www.my-site.com/foo/bar/

I you want to use longer URLs, you have to user the static routes system or the third way (your own system).
See the routing section for more information