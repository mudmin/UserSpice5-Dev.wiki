This class defines a set of methods to interact with the database.

The following methods are available:

* `DB::getConnection()` - sets up the initial connection. If you include `init.php` in your script then this is already done for you as a part of the initial setup and you will never need this
* `DB::getInstance()` - gets an instance of the class, implementing singleton logic to avoid unnecessary redundancy in resource usage.
 * Typical usage:
    `$db = DB::instance();`
    // now you can use the `$db` variable containing an object of the `DB` class
* `DB::query()` - provide an interface to execute any arbitrary SQL on the database
 * Typical usage:
    `$foo = $db->query("SELECT * FROM foo WHERE a = b AND c != d ORDER by a, b");
    // now $foo->first() or $foo->results() or $foo->error() or etc are used - see below
    $db->query("DELETE FROM foo WHERE a = ?", [27]);
    $db->query("INSERT INTO foo (a, b, c) VALUES (?, ?, ?)", ['abc', 2, 'def']);`
* `DB::queryAll()`
* `DB::findAll()`
* `DB::`
* `DB::`
* `DB::`
* `DB::`
* `DB::`
* `DB::`