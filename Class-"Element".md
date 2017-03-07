Class `Element` is the parent class of both `Form` and `FormField` (with all of their children). 

Options for `Form` (and children) are set using the 2nd argument of the constructor:

```php
$myForm = new Form([ ...not here... ], [ ...but here... ]);
```

while options for FormField_X classes are set using the 1st argument of the constructor:

```php
$myForm = new Form([
    'x' => new FormField_Text([ ...these are options for the FORMFIELD... ]),
], 
[ ...these are options for the FORM... ]);
```

Here are options of class `Element` which (therefore) can be set for any of the child classes as well:
* `elements` - All of these classes produce HTML code by combining various "elements", some of which may be repeating elements and some of which may be singleton elements. An advanced developer could examine the various classes and choose to change which elements were combined within a given class. The value passed should be an array. Very rarely should this option be used, if at all.
* `table` - set which database table a form or field is attached to
 * alias is `dbtable`
* `debug` - set a debug value (0=no debug output, 5=maximum verbosity)
* `KeepIf` - given a boolean value, keep this element if the boolean value is true or delete it if it is false
 * alias is `Keep_If`
* `DeleteIf` - given a boolean value, delete this element (whether field or form) if the boolean value is true, or keep it if the value is false
 * alias is `Delete_If`
* `DeleteIfEmpty` - On repeating element entities if the repeating element is empty (no data) then just delete the whole thing
 * alias is `Delete_If_Empty`
* `ExcludeElements` - similar to the function of the `elements` option, but instead of setting the whole array you just specify which elements you wish to exclude
 * alias is `Exclude_Elements`
* `errors` - pass a REFERENCE to a variable if you want to tie all `$errors` variables together
* `successes` - pass a REFERENCE to a variable if you want to tie all `$successes` variables together
* `NoData` - on repeating element entities if the repeating element is empty (no data) then replace that element with this string (normally an HTML-formatted message)
 * alias is `No_Data`