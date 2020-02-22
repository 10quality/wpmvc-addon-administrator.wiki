Control used as a [field type](https://github.com/10quality/wpmvc-addon-administrator/wiki/Tabs-and-fields#field-options) to display an HTML `<input[type="checkbox"]>`.

![Checkbox](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-control-checkbox.jpg)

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

                    'enabled' => [
                        'type' => 'checkbox',
                        'title' => __( 'Enabled', 'my-domain' ),
                        'description' => __( 'Checkbox additional description.', 'my-domain' ),
                        'default' => 'yes',
                        'control' => [
                            'label' => __( 'Enable my app.', 'my-domain' ),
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

| Control | Data type | Description |
| --- | --- | --- |
| `label` | `string` | An additional descriptive label to be displayed next to the checkbox. |