Control used as a [field type](https://github.com/10quality/wpmvc-addon-administrator/wiki/Tabs-and-fields#field-options) to display a dropdown (`<select>`) with all WordPress pages listed.

![Pages](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-control-pages.jpg)

**Supports all input types: `text`, `number`, `email`, `url`, `color`, `range`, `hidden`, `password`, `datetime`, `time`, `datetime-local`, `week` and any other supported by browsers.** [See list](https://www.w3schools.com/html/html_form_input_types.asp)

## Usage

```php
// Namespace and use statement...

class Settings extends Model
{
    // Class properties...

    protected function init()
    {
        // Other properties...

        $this->tabs = [
            'tab_id' => [
                'fields' => [

                    'my_page' => [
                        'type' => 'pages',
                        'title' => __( 'My Page', 'my-domain' ),
                    ],

                    // Other fields...
                ],
            ],
        ];
    }
}
```

## Control options

| Control | Data type | Description |
| --- | --- | --- |
| `wide` | `bool` | Flag that indicates if the input should display wider or small. |
| `show_option_none` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `show_option_no_change` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `option_none_value` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `value_field` | `string` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |
| `depth` | `int` | See [WordPress documentation](https://developer.wordpress.org/reference/functions/wp_dropdown_pages/#parameters). |