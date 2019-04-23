This functionality rotates around two classes: the `AssetsManager` class provides a wrapper around WordPress's built-in scripts and styles management, while the `AssetObserver` class will apply some custom handy filters for you. Let's see the details.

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
Every time you call one of these methods, the `AssetObserver` will know and two filters will be applied. The name will be based on the type of the asset you are handling, the handle name and the action performed. One will be tied to the type of the asset (script/style), the other one will be specific for that asset and the action you performed on it.
Taking into consideration the example above:
* **Generic resource-action filter**: in the example above it would be `wpfh/on_style_enqueue`
* **Specific asset-action filter**: in the example above it would be `wpfh/on_bulma_enqueue`

Here is a table which synthesizes all the possible combinations:

| Wpfh method         | WP method              | Applied filters                                              |
| ------------------- | ---------------------- | ------------------------------------------------------------ |
| `enqueue_script`    | `wp_enqueue_script`    | `wpfh/on_script_enqueue`, `wpfh/on_SCRIPTNAME_enqueue`       |
| `enqueue_style`     | `wp_enqueue_style`     | `wpfh/on_style_enqueue`, `wpfh/on_STYLENAME_enqueue`         |
| `register_script`   | `wp_register_script`   | `wpfh/on_script_register`, `wpfh/on_SCRIPTNAME_enqueue`      |
| `register_style`    | `wp_register_style`    | `wpfh/on_style_register`, `wpfh/on_STYLENAME_register`       |
| `dequeue_script`    | `wp_dequeue_script`    | `wpfh/on_script_dequeue`, `wpfh/on_SCRIPTNAME_dequeue`       |
| `dequeue_style`     | `wp_dequeue_style`     | `wpfh/on_style_dequeue`, `wpfh/on_STYLENAME_dequeue`         |
| `deregister_script` | `wp_deregister_script` | `wpfh/on_script_deregister`, `wpfh/on_SCRIPTNAME_deregister` |
| `deregister_style`  | `wp_deregister_style`  | `wpfh/on_style_deregister`, `wpfh/on_STYLENAME_deregister`   |
***
Remember: the `AssetsManager` class is responsible for wrapping the default WP methods and for triggering the `AssetObserver`. It is this object which registers the filter mentioned above.
***

## Saving conditions
If you find often repeating the same `if` condition, or instantiating the same variable across files/templates and you wish to go DRY, you can save a specific condition inside the `AssetsManager`.
You can do so by using the `add_condition` method, which accepts the following arguments:
* `string $name`: a unique identifier for the condition;
* `bool|callable $condition`: __(optional)__ a boolean value or a closure that will be evaluated on request, default `false`;
* `array $condition_args`: __(optional)__ an array with the arguments to be passed to the closure, if needed.

## Evaluating conditions
You can later evaluate your condition by using the `apply_condition` method, which accepts the following parameters:
* `string $name`: the name of a saved condition
* `array $condition_args`: __(optional)__ an array of arguments that you may want to pass to the saved condition if it is a Callable. If this parameter is not specified, the arguments used within the condition registration will be used.

Alternatively, you can use the `if` method which accepts a string (the name of a saved condition, default response: `false`), a Callable or a boolean value. This will evaluate the given condition on the fly. Please be aware that if you are passing a Callable here, you cannot specify custom arguments.

Here some examples of how you may register a condition:

```
$my_callable = function( $arg ) {
    return $arg;
};

/**
 * @var AssetsManager
 * @return AssetsManager
 */
$wpfh->add_condition( 'my_condition_one', is_bool( true ) );
$wpfh->apply_condition( 'my_condition_one' ); // true

$wpfh->add_condition( 'my_condition_two', $my_callable, [ true ] );
$wpfh->apply_condition( 'my_condition_two' ); // true

$wpfh->add_condition( 'my_condition_two', $my_callable, [ true ] );
$wpfh->apply_condition( 'my_condition_two', [ false ] ); // false

$wpfh->if( 'my_condition_one' ); // true
$wpfh->if( 'my_condition_two' ); // @throws \Exception missing arguments - You can't test condition_two with this method!
$wpfh->if( function() { return true;} ); // true
$wpfh->if( wp_script_is( 'your_script' ) ); // Return boolean

```

Here is an example of how it could be used paired with the rest of this class functionalities:

```
// File 1.php
$callable = function( $arg1, $arg2 ) {
    return is_page_template( $arg1 ) || is_page_template( $arg2 );
};
$other_condition = function() {
   return is_page_template( 'home' ) || is_page_template( 'blog );
};
/**
 * @var AssetsManager
 */
$wpfh->add_condition( 'is_the_right_template', $callable, [ 'templ-home', 'templ-blog' ] );
$wpfh->add_condition( 'is_this_or_that_template', $other_condition );
$wpfh->enqueue_script([ 'vue-component', '/path/to/vuecomponent.js' ], $wpfh->apply_condition( 'is_the_right_template' ) );
$wpfh->enqueue_script([ 'jquery-component', '/path/to/jquerycomponent.js' ], $wpfh->if( 'is_this_or_that_template' ) );


// Meanwhile, somewhere else (or in the same file, you choose):
add_filter( 'wpfh/on_vue-component_enqueue', function() {
    $wpfh = apply_filters( 'wpfh/get_helper' , '' );
    $wpfh->enqueue_script([ 'vue', '/path/to/vue.js' ]);
}, 9 ); // Priority 9 is here to ensure that Vue is enqueued BEFORE its component

add_filter( 'wpfh/on_jquery-component_enqueue', function() {
    $wpfh = apply_filters( 'wpfh/get_helper' , '' );
    $wpfh->enqueue_script([ 'jquery', '/path/to/jquery.js' ]);
}, 9 ); // Priority 9 is here to ensure that Jquery is enqueued BEFORE its component
```

## Practical implications
This approach allows you to slim the files you use to enqueue your scripts and styles. Given a set of common conditions and a set of callbacks which will register the dependencies of your components when the enqueue/register occurs, the repetitions in your code and the inevitable logic you are forced to type with a more "canonical" approach should be fairly reduced. You can focus more on importing the functionality itself rather than preparing the necessary dependencies first.
Also, with this approach you can, of course, manage more complicated scenarios, such as dequeue/deregister conflicting scripts/styles and so on.