The `FormField` class represents actual fields in the form (roughly analogous to the `<input... />` tag in HTML).

There are many classes which extend `FormField`:
* [[FormField_Text|Class "FormField_Text"]]
* [[FormField_Hidden|Class "FormField_Hidden"]]
* [[FormField_Password|Class "FormField_Password"]]
* [[FormField_Recaptcha|Class "FormField_Recaptcha"]]
* [[FormField_ButtonSubmit|Class "FormField_ButtonSubmit"]]
* [[FormField_ButtonDelete|Class "FormField_ButtonDelete"]] - identical in every way to `FormField_ButtonSubmit` except the color is red (technically it uses the bootstrap CSS class "btn-danger")
* [[FormField_ButtonAnchor|Class "FormField_ButtonAnchor"]]
 * an additional option is `href` (aliases `dest` and `link`) which gives the destination
* [[FormField_Checkbox|Class "FormField_Checkbox"]]
* [[FormField_Radio|Class "FormField_Radio"]] (multi-element)
* [[FormField_Select|Class "FormField_Select"]] (multi-element)
 * an additional option is `PlaceholderRow` (alias `Placeholder_Row`) which allows a special option at the top with text such as "Choose from the options below"
 * an additional option is `IdField` (alias `Id_Field`) which sets the field containing the ID value (normally `id` if your tables use normal conventions - that is the default if it is not set)
* [[FormField_Table|Class "FormField_Table"]] (multi-element)
 * an additional option is `td_row` (alias `table_data_row` or `TableDataRow`) which allows you to pass HTML code which will be placed between `<tr>...</tr>` in data rows. Use macros (`{FIELD_NAME}`) to fill in the data on each subsequent row.
 * an additional option is `th_row` (alias `table_head_row` or `TableHeadRow`) which allows you to pass HTML code which will be placed between `<tr>...</tr>` in the top header row.
 * an additional option is `searchable` which accepts a boolean value. When turned on, in conjunction with `FormField_SearchQ`, you can search the data in this table in real time via JavaScript
* [[FormField_SearchQ|Class "FormField_SearchQ"]]
 * only usable with `FormField_Table` where the option `'searchable' => true` has been set
* [[FormField_TabToC|Class "FormField_TabToC"]] 
* [[FormField_Textarea|Class "FormField_Textarea"]]

`FormField_X` objects will almost always be instantiated in the context of a `Form` object, so a very simple example might look like this:

```php
$myForm = new Form([
    'field_x' => new FormField_Text;
]);
```

A slightly more complete example might look like this

```php
$myForm = new Form([
    'field_x' => new FormField_Text([
        'html_element_name' => 'html element value',
        'macro_name' => 'macro value', // replaces '{macro_name}' with 'macro value' in the html element
        'other_option' => 'option value',
    ]);
], [
    'option_x' => 'value_x',
    // other FORM options
]);
```

Option names are always case insensitive. Thus `'isdbfield' => true` is identical to `'IsDbField' => true`.

`FormField` and its children inherit from class `Element` and so all of the valid options for `Element` can also be used for the `FormField_X` classes.  See [[class Element|Class "Element"]] for more details.

There are certain options which can be passed to any `FormField_X`:
* `display_lang` or `display_token` - this is a token which will be passed to `lang()` to determine the value for the `display` option (see below)
 * EXAMPLE: `'x' => new FormField_Text([ 'display_lang' => 'LANGUAGE_TOKEN_FOR FIELD_X' ])`
* `display` - the provided string will become the display value for this FormField (usually the label)
 * EXAMPLE: `'x' => new FormField_Text([ 'display' => 'The actual Label for Field X' ])`
* `value` - sets the value of the field
 * EXAMPLE: `'x' => new FormField_Text([ 'value' => 'This is the value of field X' ])`
* `valid` - sets a validation object for this field
 * can be an actual validation object
    * EXAMPLE: `'x' => new FormField_Text([ 'valid' => new Validate(['x' => ['required'=>true]]) ])`
 * can be the array used to construct a validation object (the field name is then unnecessary)
    * EXAMPLE: `'x' => new FormField_Text([ 'valid' => ['required'=>true] ])`
 * aliases include `new_valid`, `new_validate`, `validate`, and `validate_object`
* `IsDbField` - determines whether this particular field is represented in the database (`true`) or not (`false`)
 * most FormField_X objects default this to true (except `Button`, `ButtonSubmit`, `ButtonAnchor` and `SearchQ`)
 * EXAMPLE: `'x' => new FormField_Text([ 'IsDbField' => false ])`
 * aliases include `Is_DbField` and `Is_Db_Field` * alias is `SQL_From`
* `PlaceHolder` - explanatory text that is in the field itself to help the user but is not actually the value of the field
 * EXAMPLE: `'x' => new FormField_Text([ 'PlaceHolder' => 'Enter Your X Property' ])`
 * 
* `FieldId`
 * alias is `Field_Id`
* `SQLCols` - when SQL is part of the field definition, this represents the `x, y` in `SELECT x, y FROM z WHERE cond GROUP BY x ORDER BY y`
 * alias is `SQL_Cols`
* `SQLFrom` - when SQL is part of the field definition, this option sets the `z` portion
 * alias is `SQL_From`
* `SQLWhere` - when SQL is part of the field definition, this option sets the `(cond)` portion
 * alias is `SQL_Where`
* `SQLGroup` - when SQL is part of the field definition, this option sets the `x` (in `GROUP BY x`) portion
 * alias is `SQL_Group`
* `SQLOrder` - when SQL is part of the field definition, this option sets the `y` (in `ORDER BY y`) portion
 * alias is `SQL_Order`
* `SQLBindVals` - when SQL is part of the field definition and placeholders (such as `?` or `:val`) are used then this value sets the bind variables - it should be an array
 * alias is `SQL_BindVals`
* `PageItems` - when paginating this option sets how many items appear within a single page of items
 * alias is `Page_Items`
* `PageVarName` - when paginating this option sets the variable name (in `$_GET['...']`) which is used to hold what page we are on. This is necessary to specify when more than 1 paginated list is in use on the same form.
 * aliases are `PageVar_Name`, `Page_VarName`, and `Page_Var_Name`
* `Extra`
* 

