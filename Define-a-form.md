UserSpice is flexible enough that you can define a form in just about any way you want and US will just come alongside and do its thing. However, it also has certain tools which can make your life easier. Some of the most powerful of these tools are the various classes used to define forms, notably the following:

* [`DB.php`](Class DB) - this class gives a convenient set of methods to interact with the database (query, add, delete, modify) while keeping most of the "mess" behind closed doors
* `[Validate.php](Class Validate)` - this class enables you to implement most of the normal types of data validation relatively easily
* `[Forms.php](Class Forms)` - this class (with the corresponding `FormTab.php`) allow you to define sets of fields (it can also contain other sets)
* `[FormFields.php](Class FormFields)` - this class (with the corresponding `FormFieldTypes.php`) allow you to define data fields (usually corresponding to HTML input tags)

These scripts are all located in `US_ROOT_DIR/us_core/Classes` and `US_ROOT_DIR/local/Classes`. In all cases the UserSpice definition is provided in the `us_core/Classes`. That definition is inherited by the classes defined in the scripts in `local/Classes`. You should avoid making changes to any files under `us_core/` (to avoid difficulties with future upgrades) but you can customize the code in `local/` in any way you want.

By judicious use of these classes you can dramatically decrease the complexity of your code while still providing advanced capabilities and styling the web-site in a standard way.

Please follow the links above for more details about each of the scripts containing these classes.