The save process is handled by the add-on. No additional code needs to be added.

## Save message
![Save message](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-success-message.jpg)

To change the default success message, use the model's `save_message` property in the `init()` method, like this:
```php
// Namespace and use statement...

class Settings extends Model
{
    // Class properties...

    protected function init()
    {
        $this->save_message = __( 'Hooray! Settings have been saved!', 'my-domain' ); 
    }
}
```

## Errors and validations
![Error message](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-error-message.jpg)

Use field options `validate_callback` and `validate_message`, as described in the [field options article](https://github.com/10quality/wpmvc-addon-administrator/wiki/Tabs-and-fields#field-options), to apply custom validation and reporting.
