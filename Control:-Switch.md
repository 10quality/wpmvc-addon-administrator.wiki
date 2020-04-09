Control used as a [field type](https://github.com/10quality/wpmvc-addon-administrator/wiki/Tabs-and-fields#field-options) to display a on/off switch.

![Switch](https://www.wordpress-mvc.com/wp-content/uploads/2020/04/wpmvc-administrator-wordpress-switch.jpg)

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

                    'field_id' => [
                        'type' => 'switch',
                        'title' => __( 'Switch', 'my-domain' ),
                        'default' => true,
                    ],

                    'is_on' => [
                        'type' => 'switch',
                        'title' => __( 'Switch 2', 'my-domain' ),
                        'description' => __( 'On / Off switch.' ),
                        'default' => false,
                    ],

                    // Other fields...
                ],
            ],
        ];
    }
}
```