This class defines a set of methods to interact with the database.

The following methods are available:

* `DB::getConnection()` - sets up the initial connection. If you include `init.php` in your script then this is already done for you as a part of the initial setup and you will never need this
* `DB::getInstance()` - gets an instance of the class, implementing singleton logic to avoid unnecessary redundancy in resource usage.
 * Typical usage:
    `$db = DB::instance();`  
    // now you can use the `$db` variable containing an object of the `DB` class
* `DB::query()` - provide an interface to execute any arbitrary SQL on the database
 * Typical usage:  
    `$foo = $db->query("SELECT * FROM foo WHERE a = b AND c != d ORDER by a, b");`  
    `// now $foo->first() or $foo->results() or $foo->error() or etc are used - see below`  
    `$db->query("DELETE FROM foo WHERE a = ?", [27]);`  
    `$db->query("INSERT INTO foo (a, b, c) VALUES (?, ?, ?)", ['abc', 2, 'def']);`  
* `DB::queryAll($table,$where=[], $orderBy=null, $bindvals=[])`
 * a shortcut to simple `"SELECT * FROM single-table ...` types of queries
 * `$table` is the name of the table and is required
 * `$where` can be either a string (in which case it is inserted directly into the SQL verbatim) or an array of 3 elements (in which case the elements correspond to  
    `[0=>'a', 1=>'!=', 2=>578]`  
    to create the SQL WHERE condition  
    `a != 578`)
 * `$orderBy` is an array of field names
 * `$bindvals` is an array of values which will be bound to the query through any `:val` or `?` placeholders
   * *It is beyond the scope of this help document to teach secure SQL usage, but values (especially when provided by a user) should* **always** *be implemented by placeholders and bound values rather than being placed directly in the SQL query string*
 * Typical usage:  
    `$fooQ = $db->queryAll("foo", ['a', '!=', '?'], ['a', 'b'], [578]);`  
    // corresponds to this call to `DB::query()`:  
    `$db->query("SELECT * FROM foo WHERE a != ? ORDER BY a, b", [578]);`  
* `DB::findAll()`
* `DB::queryById()`
* `DB::findById()`
* `DB::get()`
* `DB::delete()`
* `DB::deleteById()`
* `DB::action()`
* `DB::insert()`
* `DB::update()`
* `DB::results()`
* `DB::first()`
* `DB::found()`
* `DB::count()`
* `DB::error()`
* `DB::errorString()`
* `DB::lastId()`
* `DB::getQueryCount()`
* `DB::getAttribute()`