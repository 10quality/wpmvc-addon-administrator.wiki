Control used as a [field type](https://github.com/10quality/wpmvc-addon-administrator/wiki/Tabs-and-fields#field-options) to display media (call to Media uploader / Media Library).

![Media](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-control-media.jpg)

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

                    'image' => [
                        'type' => 'media',
                        'title' => __( 'Image' ),
                    ],

                    'file_url' => [
                        'type' => 'media',
                        'title' => __( 'File URL' ),
                        'description' => __( 'Custom file upload.' ),
                        'control' => [
                            'type' => 'url',
                            'show_icon' => false,
                            'show_input' => true,
                            'wide' => true,
                            'button_label' => __( 'Add file' ),
                        ],
                    ]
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
| `type` | `string` | `id` (Default) returns the attachment ID (only works on images). `url` returns the attachment url. |
| `wide` | `bool` | Flag that indicates if the input should display wider or small. |
| `show_icon` | `bool` | Flag that indicates if the button should display media icon. Default: `true` |
| `show_input` | `bool` | Flag that indicates if the hidden input should be displayed. Default: `false` |
| `button_label` | `string` | Button label. Default: `Add media` |