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