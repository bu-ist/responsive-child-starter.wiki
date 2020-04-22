The Responsive Child Starter theme has built in section files for each action hook to help you get started in development. When you enable action hooks, you can quickly see where it's possible to inject content outside the content area sitewide, and add your own HTML in - even if you're not a PHP developer.

## Quick Start

1. Add the following to **functions.php**: 
   * `define( 'RESPONSIVE_ENABLE_ALL_DEV_HOOKS', true );`
1. Identify the hook you'd like to use - for example, `r_after_opening_container_inner`
1. Find the matching template part in the **php-dev folder**: `php-dev/r_after_opening_container_inner.php`
1. Write your HTML in the template part
1. Once you've decided which hooks to use, you can [limit the hooks which show](https://github.com/bu-ist/responsive-child-starter/wiki/Action-Hooks-for-Rapid-Development#limit-which-hooks-show) and remove the constant to turn all hooks on from step one.

## Some things to know

- Because our parent theme, Responsive Framework, is under active development, the best source of truth for available action hooks is in the [Responsive Framework GitHub Repo](https://github.com/bu-ist/responsive-framework/).
- If you see hooks that are missing, please ask a developer to update the this starter theme with the new hooks.
- These section files are intended for initial development purposes only, and should be replaced with stable backend code before deploying to live/staging.
- If you see the need for a new hook, please see if there is an existing issue or add a new issue on the GitHub repo. https://github.com/bu-ist/responsive-framework/issues
- All action hooks are turned off by default in the responsive-child-starter theme. Turn on only the hooks required.
- There are no default styles for action hooks and sections - those are up to you to provide.

## Limit which hooks show
You probably don't want every hook to show once you've decide which hooks to use. Luckily, it's easy to limit these so that only the hooks you want to use show on the page.

Decide what hooks to use, for example `r_after_opening_container_inner`.

In the `php-dev` file in the `$hooks` array change the value for `r_after_opening_container_inner` to true.

```
	$hooks = array(
		// Branding hooks.
		'r_before_opening_wrapper'          => false,
		'r_after_opening_wrapper'           => false,
		'r_before_opening_container_outer'  => false,
		'r_after_opening_container_outer'   => false,
		'r_before_opening_container_inner'  => true,
		'r_after_opening_container_inner'   => false,
```

Locate the corresponding file `r-after-opening-container-inner.php`. Notice that the file names are the same as the hook name using hyphens - instead of underscores _.

```
PHP-DEV/
   ...
   r-after-opening-body-tag.php
   r-after-opening-container-inner.php
   ...
```

In the `r-after-opening-container-inner.php` file add HTML code. Code CSS and SASS as usual in the css-Dev folder.

Before
```
<?php
/**
 * This is a file stub for rapid development.
 *
 * Replace the HTML below for rapid development.
 *
 * The filename corresponds to the action hook.
 *
 * @package responsive-child-starter
 */

global $hook_messages; // Global OK will only be used in development stage.
echo wp_kses_post( $hook_messages['r_after_opening_container_inner'] );

```

After

```
<?php
/**
 * This is a file stub for rapid development.
 *
 * Replace the HTML below for rapid development.
 *
 * The filename corresponds to the action hook.
 *
 * @package responsive-child-starter
 */
?>

<h1>HTML Markup goes here</h1>
```

This allows for a quick start to HTML and CSS/SASS coding for a section in the correct place within the theme.

When the section is ready, ask the developer assigned to the project to move the HTML code to a normal file and add the PHP.

### Using PHP-DEV templates

This starter theme has been setup with a section for every action hook, and an
add_action to activate every action hook in responsive-framework.


These templates are meant for use for rapid HTML and CSS development only. Any
code added to these templates must be moved to production ready templates by a
developer prior to launch.

The following must be deleted before going live:

* In the theme `functions.php` file
  * require_once 'php-dev/dev-functions.php';
  * add_filter( 'after_setup_theme', 'dev_sections' );
* The entire `php-dev` folder.

To add HTML to a specific hook find the corresponding hook name in the $hooks
array and change it's value to `true`. Add HTML sample code to the corresponding
file in the `php-dev` folder.

Note: The hooks use `_` underscores and the filenames use `-`, and are otherwise
identical.

Note: To see all current hooks visit
[Responsive Framework](https://github.com/bu-ist/responsive-framework)