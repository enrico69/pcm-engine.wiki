
The lazy loading is a technique to use a method to access to an object with is not instancied in the contstructor.
In our case, imagine the controller to manage you books collection. To interact in the database, you need to use a _dbFunctions_Books.class.php_.

>private $managerBooks = null;
>
>private function getManagerBooks(){
>if($this->managerBooks == null){
>		$this->managerBooks = new DbFunctions_books();
>	}
>	return $this->managerBooks;
>}

If you are accessing a method which doesn't need the manager, the class _dbFunctions_Books_ won't be used. In other situation, it will be once, no matter how much time you need it.
$myBooks = $this->getManagerBooks()->find(4); //Find the book with id 4.