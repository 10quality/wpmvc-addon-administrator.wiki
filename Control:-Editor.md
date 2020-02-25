Control used as a [field type](https://github.com/10quality/wpmvc-addon-administrator/wiki/Tabs-and-fields#field-options) to display a text editor (based on [`wp_editor()`](https://developer.wordpress.org/reference/functions/wp_editor/)).

![Editor](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-text-editor.jpg)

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

                    'editor_field' => [
                        'type' => 'editor',
                        'title' => __( 'Text editor' ),
                        'description' => __( 'Editor description, this outputs <i>wp_editor()</i>.' ),
                        'control' => [
                            'media_buttons' => true,
                            'drag_drop_upload' => true,
                            'textarea_rows' => 6,
                        ],
                    ],

                    // Other fields...
                ],
            ],
        ];
    }
}
```

## Control options

All the editor `$settings` listed [here](textarea_rows).