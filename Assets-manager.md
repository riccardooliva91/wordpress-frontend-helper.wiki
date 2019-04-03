The `AssetsManager` class provides a wrapper around WordPress's built-in scripts and styles management.

### Obtaining an `AssetsManager` instance
You can obtain an instance of this object in two ways.
* Directly, by the `wpfh/get_assets_manager` filter:

```
$assets_manager = apply_filters( 'wpfh/get_assets_manager' , '' );
```

* Via the `Wpfh` class itself (see homepage for more data about this class):

```
$wpfh = apply_filters( 'wpfh/get_helper' , '' );
$assets_manager = $wpfh->get_manager();
```

***
Please note that these filters, as the other I will use in this documentation and in the code, will use a second parameter which may be `null` or an empty string. This is because A PHP notice will be triggered otherwise, since by definition a filter must have at least one parameter.
***


## Managing assets
This class is a wrapper around the following wp functions: `wp_enqueue_style`, `wp_enqueue_script`, `wp_register_style`, `wp_register_script`, `wp_dequeue_style`, `wp_dequeue_script`, `wp_deregister_style`, `wp_deregister_script`.
In order to refer to them, you should call the same method without the `wp_` prefix:

```
/**
 *@var AssetsManager
 */
$wpfh->enqueue_style([ 'bulma', '/path/to/bulma.css' ]);
```