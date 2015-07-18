The `Shortcode` wrapper class was created so we could have a convenient way to filter a single shortcode's output.

The `add()` and `remove()` methods serve as wrappers to the `\add_shortcode()` and `\remove_shortcode()` core WordPress functions that handle shortcode registration. `add()` does some additional checking so you don't accidentally overwrite an existing shortcode (it throws an `\Exception` if the tag name is already in use).

### Usage

#### Filtering a shortcode's output

As of this writing, WordPress does not allow you to filter the output of a single shortcode in a convenient manner.  You could hook a filter function to `the_content`, but it wouldn't be easy to tell a shortcode's output from the rest of the post's content.

When using this class and its methods to register a shortcode, your callback is not hooked directly. Instead, we're hooking the `output()` method to invoke your callback and then apply the `syllables/shortcode/output` filter on its output.

This becomes especially useful when filtering the output of existing shortcodes. For example:

```php
// Re-register the `[gallery]` shortcode using our wrapper:
$gallery_shortcode = new \Syllables\Shortcode( 'gallery', '\gallery_shortcode' );
$gallery_shortcode->replace();

/**
 * Remove HTML breaks from the default `[gallery]` shortcode.
 */
\add_filter( 'syllables/shortcode/output', function ( $output, $atts, $content, $tag ) {
    if ( $tag === 'gallery' ) {
        $content = \preg_replace( '/<br([^>]+)>/mi', '', $output );
    }
    return $output;
} );
```

#### Custom shortcode subclass

`Shortcode` can be used as a base class for implementing custom shortcodes by overriding the `render()` method. If you do this, you should not pass a callback to the constructor since it will be ignored anyway.

```php
/**
 * Custom shortcode class.
 */
class Custom_Shortcode extends \Syllables\Shortcode {

	/**
	 * Custom shortcode implementation.
	 *
	 * @param  array  $atts    The shortcode's attributes.
	 * @param  string $content (Optional) Content enclosed in shortcode.
	 * @param  string $tag     (Optional) Shortcode tag being rendered.
	 * @return string          The rendered shortcode.
	 */
	public function render( $atts, $content = null, $tag = null ) {
		// Your code, which should return the rendered content.
	}
}

// Create and hook the `[custom]` (or `[custom][/custom]`) shortcode:
$custom_shortcode = new Custom_Shortcode( 'custom' );
$custom_shortcode->add();
```

### Deprecation Notice

* The `syllables/shortcode/render` filter triggered by the `render()` method is deprecated. You are encouraged to use the `syllables/shortcode/output` filter instead, which is always triggered before outputting the shortcode.