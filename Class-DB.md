This class defines a set of methods to interact with the database.

The following methods are available:

* `DB::getConnection()` 
 * Sets up the initial connection. If you include `init.php` in your page (or use `master_form.php`) then this is already done for you as a part of the initialization (using the database credentials you configured during installation) and you will never need to explicitly call this method - you will just use the connection via `DB::getInstance()` and the other methods below.
* `DB::getInstance()` 
 * Gets an instance of the class, implementing singleton logic to avoid unnecessary redundancy in resource usage. This method is used often - whenever you are going to access the database and don't already have an object of class `DB` in a variable available to your code. In other words, almost every time you use the database you will use this method immediately beforehand.
 * Typical usage:  
    `$db = DB::instance();`  
    // now you can use the `$db` variable containing an object of the `DB` class
* `DB::query($sql, $bindvals=[])` 
 * Provide an interface to execute an arbitrary SQL command
 * Function Arguments:
    * `$sql` is the string containing the SQL command to be executed
    * `$bindvals` (optional) is an array of values which will be bound to the query through any `:val` or `?` placeholders found in `$sql`
       * *It is beyond the scope of this help document to teach secure SQL usage, but values (especially when provided by a user) should* **always** *be put in SQL by means of placeholders and bound values rather than being placed directly in the SQL query string*
 * Return value: always an object of class `DB`
 * Typical usage:  
    `$foo = $db->query("SELECT * FROM foo LEFT JOIN bar WHERE foo.a = bar.b");`  
    `$bar = $db->query("SELECT * FROM bar WHERE a = ? AND c != ? ORDER by a, b", ['a', 27]);`  
    `// now $foo->first() or $foo->results() or etc are used - see below`  
    `$db->query("DELETE FROM foo WHERE a = ?", [27]);`  
    `$db->query("INSERT INTO foo (a, b, c) VALUES (?, ?, ?)", ['abc', 2, 'def']);`  
* `DB::queryAll($table,$where=[], $orderBy=null, $bindvals=[])`
 * a shortcut to simple `"SELECT * FROM single-table ...` types of queries
 * Function Arguments:
  * `$table` is the name of the table and is required
  * `$where` can be either a string (in which case it is inserted directly into the SQL verbatim) or an array of 3 elements (in which case the elements correspond to  
    `[0=>'a', 1=>'!=', 2=>578]`  
    to create the SQL WHERE condition  
    `a != 578`)
  * `$orderBy` is an array of field names
  * `$bindvals` is an array of values which will be bound to the query through any `:val` or `?` placeholders
 * Return value: always an object of class `DB`
 * Typical usage:  
    `$fooQ = $db->queryAll("foo", ['a', '!=', '?'], ['a', 'b'], [578]);`  
    // corresponds to this call to `DB::query()`:  
    `$fooQ = $db->query("SELECT * FROM foo WHERE a != ? ORDER BY a, b", [578]);`  
 * `queryAll()` always returns an object of the class `DB`. This facilitates chaining, but requires explicit checking of the `DB::error()` to respond properly to error conditions
* `DB::findAll()`
 * `findAll` is identical to `queryAll` (above) except if an error occurs `findAll()` returns `false` rather than an object of class `DB`. This inhibits chaining such as this code with `queryAll()`:  
    `foreach ($db->queryAll(...)->results() as $x) {`  
    `  ...`  
    `}`  
    But the `findAll()` return value (false on error) provides for a more implicit type of error checking such as this code:  
    `if ($db->findAll(...)) {`  
    `  ...`  
    `}`  
    Use whichever method fits your preferred style of coding.
 * Return value: if the query was successful, returns an object of class `DB`; if an error occurred, returns `false`
* `DB::queryById($table, $id)`
 * This is a shortcut to an SQL query `$db->query("SELECT * FROM foo WHERE id = ?", [$id]);`
 * Typical usage:  
    `$id = $_GET['id'];`  
    `$fooR = $db->queryById("foo", $id);`  
 * Return value: always an object of class `DB`
* `DB::findById($table, $id)`
 * See `DB::queryById()` above for an explanation of usage
 * Return value: if the query was successful, returns an object of class `DB`; if an error occurred, returns `false`
 * `findById()` is to `queryById()` as `findAll()` is to `queryAll()` above. They differ only according to their return value if an error occurs.
 * Typical usage:  
    `$id = $_GET['id'];`  
    `if ($fooQ = $db->findById("foo", $id)) {`  
    `  // do something with success using $fooQ->first() or $fooQ->results()`  
    `}`  
* `DB::get($table, $where, $orderBy)`
 * an alias for `DB::findAll()` (see above)
* `DB::delete($table, $where)`
 * Implementation of the SQL command `DELETE FROM ... WHERE ...`
 * See `DB::queryAll()` above for an explanation of the arguments
 * Typical usage:  
    `$db->delete('foo', 'id = ?', [$id]);`
* `DB::deleteById($table, $id)`
 * A shortcut to the SQL `DELETE` command when the `WHERE` clause is simply `id = x`
 * Typical usage:  
    `$db->delete('foo', $id); // identical to the example in DB::delete() above`
* `DB::action()`
 * An internal method, not explicitly private but not normally used
* `DB::insert($table, $fieldlist)`
 * Implementation of the SQL command `INSERT INTO ... `
 * The `$fieldlist` variable represents a hash where the key is the column name and the value is the value to be inserted into that column
 * Typical usage:  
    `$fields = ['my_varchar_column' => 'a', 'my_integer_column' => 27];`  
    `$db->insert('foo', $fields);`  
 * Values are securely bound
* `DB::update($table, $id, $fields)`
 * Implementation of the SQL command 
    `$db->query("UPDATE ... SET my_varchar_column = ?, my_integer_column = ? WHERE id = ?", ['abc', 27, $id]);`
 * See `DB::insert()` for an explanation of the `$fieldlist` argument
 * Typical usage:  
    `$fields = ['my_varchar_column' => 'a', 'my_integer_column' => 27];`  
    `$db->update('foo', $id, $fields);`  
 * Values are securely bound
* `DB::results()`
 * Typical usage:  
* `DB::first()`
 * Typical usage:  
* `DB::found()`
 * Typical usage:  
* `DB::count()`
 * Typical usage:  
* `DB::error()`
 * Typical usage:  
* `DB::errorString()`
 * Typical usage:  
* `DB::lastId()`
 * Typical usage:  
* `DB::getQueryCount()`
 * Typical usage:  
* `DB::getAttribute()`
 * Typical usage:  
