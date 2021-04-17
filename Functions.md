## Functions

This page contains documentation for functions you might need when adding functionality to the parent theme. There aren't many so far; most functions are specific to the theme functions, and aren't really for development.

### cfg()

You'll need this one if you're defining—or checking—a site's config variable.

`cfg()` checks or retrieves a value specified in a child theme's `_config.php` file. This is typically used in wp-vassar-parent to determine the behavior of the underlying template; basically a way of configuring a child theme's markup without having to modify the parent theme template or add overrides in the child theme. However, it could also be used in a child theme, if that theme had a template with functionality that depended on config settings.

`cfg()` has three parameters, two of which are optional.

`cfg($setting, $get_value:false, $default:'')`

* `$setting`: _string_. The name of the configuration setting to check. This should be specified in quotes. Used on its own, `cfg('SETTING__NAME')` will return either true or false; true if the setting is set to true or a string, and false if it doesn't exist or is set to false.
* `$get_value`: _boolean_, false by default. If true, `cfg()` returns the string value of the setting instead of a boolean.
* `$default`: _string_, empty by default. Specifies a default value that `cfg()` should return instead of false. **Not implemented yet.**

`cfg('POST__SHOW_AUTHOR')` - must include quotes on setting name.