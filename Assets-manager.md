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

As you may guess, these are the first two parameters which `wp_enqueue_style` uses. Each method accepts 3 arguments:
* `array $args`: the arguments that will be passed to the corresponding wp method;
* `bool|Callable $condition`: _(optional)_ a `true/false` value of a closure that will be evaluated
* `array $condition_args`: _(optional)_ array of arguments that will be passed to the closure, if required.

## Dynamic filters
Every time you call one of these methods, two filters will be applied. The name will be based on the type of the asset you are handling, the handle name and the action performed. One will be tied to the type of the asset (script/style), the other one will be specific for that asset and the action you performed on it.
Taking into consideration the example above:
* **Generic resource-action filter**: in the example above it would be `wpfh/on_style_enqueue`
* **Specific asset-action filter**: in the example above it would be `wpfh/on_bulma_enqueue`

Here is a table which synthesizes all the possible combinations:

| Wpfh method         | WP method              | Applied actions                                              |
| ------------------- | ---------------------- | ------------------------------------------------------------ |
| `enqueue_script`    | `wp_enqueue_script`    | `wpfh/on_script_enqueue`, `wpfh/on_SCRIPTNAME_enqueue`       |
| `enqueue_style`     | `wp_enqueue_style`     | `wpfh/on_style_enqueue`, `wpfh/on_STYLENAME_enqueue`         |
| `register_script`   | `wp_register_script`   | `wpfh/on_script_register`, `wpfh/on_SCRIPTNAME_enqueue`      |
| `register_style`    | `wp_register_style`    | `wpfh/on_style_register`, `wpfh/on_STYLENAME_register`       |
| `dequeue_script`    | `wp_dequeue_script`    | `wpfh/on_script_dequeue`, `wpfh/on_SCRIPTNAME_dequeue`       |
| `dequeue_style`     | `wp_dequeue_style`     | `wpfh/on_style_dequeue`, `wpfh/on_STYLENAME_dequeue`         |
| `deregister_script` | `wp_deregister_script` | `wpfh/on_script_deregister`, `wpfh/on_SCRIPTNAME_deregister` |
| `deregister_style`  | `wp_deregister_style`  | `wpfh/on_style_deregister`, `wpfh/on_STYLENAME_deregister`   |