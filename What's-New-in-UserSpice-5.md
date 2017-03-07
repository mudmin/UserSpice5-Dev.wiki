Most concepts have remained the same, but a significant percentage of the code has been re-written.

# Permissions are now Groups
* UserSpice used to have a concept of "permissions" which has been renamed to "groups" and broadened to be a standard definition of users and groups.
* Groups can be nested within one another to a depth of 4. (This can be easily increased if your particular application requires a greater depth.) This allows representation of an entire org-chart with authorizations being potentially inherited appropriately.
* Groups can be grouped by `grouptypes`.
* Members of groups can be given certain `roles` and permissions can be granted or withheld on the basis of these `roles`.

# Changes to the `DB` class
* Security has been improved. In certain areas values were being inserted into dynamically generated SQL rather than the correct use of bind values. That has been fixed everywhere.
* The order of the arguments in findById has been switched for consistency. Previously every method in `DB` except this function listed the table first and the id second whereas it was switched in this function. That has been switched and __any code which depends on the use of this function will need to be changed.__
* The addition of the `queryAll()` and `queryById()` methods. These are analogous to `findAll()` and `findById()` except the query* versions always return an object whereas the find* versions return false if an error occurs. This facilitates chaining with the query* versions of these functions if that is your preference.
* $orderBy argument has been added to several methods to allow sorting.

# Addition of the `Form` and `FormField` classes (with `Element`, `Form*` and `FormField_*` classes)
All these forms are completely new and now form the backbone of UserSpice. You do not have to use them in your own development, but you will find your efficiency and consistency greatly improved if you take the time to learn them and use them.