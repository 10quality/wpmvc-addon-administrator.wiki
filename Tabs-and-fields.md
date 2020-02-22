Tabs and fields should be added using the `tabs` array property inside the `init()` method of the [Settings Models](https://github.com/10quality/wpmvc-addon-administrator/wiki/Settings-Model).

## Tabs
![Settings tabs](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-tabs.jpg)

Use the `tabs` property to add multiple tabs:
```php
// Namespace and use statement...

class Settings extends Model
{
    // Class properties...

    protected function init()
    {
        $this->tabs = [
            'tab_id' => [...],
            'tab_id2' => [...],
            ...
        ];
        $this->default_tab = 'tab_id';
    }
}
```

Each `tab_id` must be unique, they are key to identify fields and to make the settings function properly. Use the property `default_tab` to indicate which tab should display by default.

### No tabs

If your settings will not have multiple tabs, you can use `self::NO_TAB` as tab ID (this is also the default tab value):
```php
// Namespace and use statement...

class Settings extends Model
{
    // Class properties...

    protected function init()
    {
        $this->tabs = [
            self::NO_TAB => [...],
        ];
    }
}
```

### Tab options

The following are the tab options that can be configured:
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

                // The tab title to display in the tab nav menu and tab section title.
                'title' => __( 'Tab #1' ),

                // Optional tab description. Default: null
                'description' => __( 'Tab description' ),

                // Font Awesome v4 icon. Default: null
                'icon' => 'fa-star',

                // Flag that indicates if fields should be wrapped in a form
                // with a submit button. Default: true
                'submit' => false,

                // Flag that indicates if tab section title should display. Default: true
                'show_title' => false,

                // List of fields to display. Default: Empty array
                'fields' => [],

            ],

            // Other tabs...
        ];
    }
}
```

## Fields
![Fields](https://www.wordpress-mvc.com/wp-content/uploads/2020/02/wpmvc-administrator-wordpress-settings.jpg)