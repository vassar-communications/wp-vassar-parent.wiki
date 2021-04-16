# Actions

The Vassar Parent Theme includes, throughout the template files, [action hooks](https://developer.wordpress.org/plugins/hooks/actions/): slots that can be used by a plugin or child theme. I've been adding them as I need them, so there aren't a lot yet.

Action hooks are useful because they allow site-specific modifications without editing the underlying parent-theme template. If there's something we find we need to keep adding to different sites, that might ultimately have to be integrated into the parent-theme template, but since major adjustments to the parent theme should be done as sparingly as possible, I think the best approach is to start with hooks and add the desired functionality in the child theme or plugin. Action hooks are safer because they don't—assuming they're namespaced to avoid conflicts with existing hooks—result in new markup or functionality on their own; they simply provide a placeholder where those could be added.


Some example uses:

* If you needed to wrap something—say, post metadata—in a specific div that wasn't already part of the template, you might use actions before and after the metadata to insert the opening and closing `<div>` element.
* If you wanted to place an element right after a blog post's content—like an email signup form, which I'm doing on the Pharos site right now—you could insert that form via the `vassarparent__after_entryContent` hook.


## How it works

The basic code is pretty simple:

```
// The action callback function.
function example_callback( $arg1, $arg2 ) {
    // (maybe) do something with the args.
}
add_action( 'example_action', 'example_callback', 10, 2 );
```

* [See more examples](https://developer.wordpress.org/reference/functions/do_action/)





## Namespacing

WordPress comes with [a lot of its own hooks](https://developer.wordpress.org/reference/hooks/), so you want to make sure you name your hooks so as not to conflict with any existing ones. When adding an action hook, use the following guidelines:

`vassarparent__[before/after]_[element]`

See the list of Vassar Parent Theme actions below.


## The actions

* `vassarparent__before_header` - Runs right before the opening `header` tag (first element inside `site-main`).
* `vassarparent__before_entryContent` - Runs right before the starting tag for `entry__content`.
* `vassarparent__after_entryContent` - Runs right after the closing tag for `entry__content`.


# Filters

I haven't set up any filters in the Vassar Parent Theme so far, but if I do, they'll go here.

