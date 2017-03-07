The `FormField` class represents actual fields in the form (roughly analogous to the `<input... />` tag in HTML).

There are many classes which extend `FormField`:
* [[FormField_Text|Class "FormField_Text"]]
* [[FormField_Hidden|Class "FormField_Hidden"]]
* [[FormField_Password|Class "FormField_Password"]]
* [[FormField_Recaptcha|Class "FormField_Recaptcha"]]
* [[FormField_ButtonSubmit|Class "FormField_ButtonSubmit"]]
* [[FormField_ButtonDelete|Class "FormField_ButtonDelete"]] - identical in every way to `FormField_ButtonSubmit` except the color is red (technically it uses the bootstrap CSS class "btn-danger")
* [[FormField_ButtonAnchor|Class "FormField_ButtonAnchor"]]
* [[FormField_Checkbox|Class "FormField_Checkbox"]]
* [[FormField_Radio|Class "FormField_Radio"]] (multi-element)
* [[FormField_Select|Class "FormField_Select"]] (multi-element)
* [[FormField_Table|Class "FormField_Table"]] (multi-element)
* [[FormField_SearchQ|Class "FormField_SearchQ"]]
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
 * aliases include `Is_DbField` and `Is_Db_Field`


