## Fragment caching

Fragment caching stores and reuses previously rendered HTML snippets that are expensive to generate.  Simply wrap the example structure below around your existing code to cache its output and speed things up a bit.

### Usage

#### Cache an object method call

The `cache()` method will cache the output of any `callable` object you pass it.  For example, here's how to cache the output of an object instance method:

```php
$fragment = new \Syllables\Cache\Fragment( 'unique-key', 3600 );

// The method $object->method() should output a result, otherwise
// nothing will be cached.

$fragment->cache( array( $object, 'method' ) );
```

#### Cache a closure

Starting in version 5.3, PHP also handles closures. Being `callable` objects, they're fully supported by the `cache()` method:

```php
$fragment = new \Syllables\Cache\Fragment( 'unique-key', 3600 );

$fragment->cache( function () {
    // Your code goes here. It should output a result, otherwise
    // nothing will be cached.
} );
```

#### Cache a closure with variables from the parent scope

You can access variables from the parent scope by declaring them via the `use` keyword:

```php
$fragment = new \Syllables\Cache\Fragment( 'unique-key', 3600 );

$variable = '';

$fragment->cache( function () use ( &$variable ) {
    // Your code that references $variable goes here. It should
    // output a result, otherwise nothing will be cached.
} );
```

#### Flush the fragment cache

The `flush()` method will clear the cache for a particular key.

```php
use Syllables\Cache\Fragment;

$fragment = new Fragment( 'unique-key' );
$fragment->flush();
```