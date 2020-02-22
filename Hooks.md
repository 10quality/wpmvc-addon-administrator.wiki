List of important WordPress hooks:

## administrator_models
```php
add_filter( 'administrator_models', function( $models ) { ... } );
```
Triggered during admin init, to initialize the Add-on.

#### Parameters
| Parameter | Data type | Description |
| --- | --- | --- |
| *$models* | `array` | Array with the list of registered settings models. |

#### Returns
| Data type | Description |
| --- | --- |
| `array` | Array with the list of registered settings models. |

***
## administrator_controls
```php
add_filter( 'administrator_controls', function( $controls ) { ... } );
```
Triggered during admin init, to initialize the Add-on.

#### Parameters
| Parameter | Data type | Description |
| --- | --- | --- |
| *$controls* | `array` | Array with the list of registered controls. |

#### Returns
| Data type | Description |
| --- | --- |
| `array` | Array with the list of registered controls. |

***
## administrator_preload_model_{model_id}
```php
add_filter( 'administrator_preload_model_{model_id}', function( $model, $current_tab) { ... }, 10, 2 );
```
Triggered before the model is loaded, right after the `$model` and `$current_tab` are identified.

#### Parameters
| Parameter | Data type | Description |
| --- | --- | --- |
| *$model* | `object` | Settings model. |
| *$current_tab* | `string` | Current tab. |

#### Returns
| Data type | Description |
| --- | --- |
| `object` | Settings model. |

***
## administrator_settings_before_save_{model_id}
```php
add_filter( 'administrator_settings_before_save_{model_id}', function( $model, $current_tab) { ... }, 10, 2 );
```
Triggered before the model is saved, right after the `$model` has been loaded from the database.

#### Parameters
| Parameter | Data type | Description |
| --- | --- | --- |
| *$model* | `object` | Settings model. |
| *$current_tab* | `string` | Current tab. |

#### Returns
| Data type | Description |
| --- | --- |
| `object` | Settings model. |

***
## administrator_model_{model_id}
```php
add_filter( 'administrator_model_{model_id}', function( $model, $current_tab) { ... }, 10, 2 );
```
Triggered before rendering, after the `$model` has been loaded and saved.

#### Parameters
| Parameter | Data type | Description |
| --- | --- | --- |
| *$model* | `object` | Settings model. |
| *$current_tab* | `string` | Current tab. |

#### Returns
| Data type | Description |
| --- | --- |
| `object` | Settings model. |