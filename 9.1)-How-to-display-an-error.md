If you are in a controller, in a DbFunctions or in an Entities, you can launch an error with :

>$this->Error->start("Message", "Header");

* Message = html code or your own message
* Header = optionnal, if you give an existing header, eg '404', it will send the corresponding header before displaying the message.
Otherwise, a fatal error will be raised.

Note that the message is displayed roughly in the layout. You can create a special view and special templates. For this, edit the controllers_Error.class.php