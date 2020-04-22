The Responsive Child Starter theme has built in section files for each action hook to help you get started in development. When you enable action hooks, you can quickly see where it's possible to inject content outside the content area sitewide, and add your own HTML in - even if you're not a PHP developer.

## Quick Start

1. Add the following to **functions.php**: 
   * `define( 'RESPONSIVE_ENABLE_ALL_DEV_HOOKS', true );`
1. [Identify the hook you'd like to use](#identify-the-best-hook-to-use) - for example, `r_after_opening_container_inner`
1. [Find the matching template part](#find-the-matching-template-part) in the **php-dev folder**: `php-dev/r_after_opening_container_inner.php`
   * _Note: The hooks use `_` underscores and the filenames use `-`, but are otherwise
identical._
1. [Write your HTML](#add-your-html) in the template part
1. Once you've decided which hooks to use, you can [limit the hooks which show](#limit-which-hooks-show) and remove the constant to turn all hooks on from step one
1. [Finalize your code for launch](#before-launch)

## Some things to know

- Because our parent theme, Responsive Framework, is under active development, the best source of truth for available action hooks is in the [Responsive Framework GitHub Repo](https://github.com/bu-ist/responsive-framework/).
   - If you see hooks that are missing, please [create an issue in this repo](https://github.com/bu-ist/responsive-child-starter/issues/new) to update the starter theme with the missing hooks.
- These section files are intended for initial development purposes only, and should be replaced with stable backend code before deploying to live/staging.
- If you see the need for a new hook, please [create an issue in the Responsive Framework repo](https://github.com/bu-ist/responsive-framework/issues).
- All action hooks are turned off by default in the responsive-child-starter theme. Turn on only the hooks required.
- There are no default styles for action hooks and sections - those are up to you to provide.

## Usage
### Identify the best hook to use

When you [enable all hooks](#quick-start), it might be tough to tell which hook at first to use. Below, several hooks show at once, and our example hook, `r_after_opening_container_inner`, is circled in red.

<img width="700" style="margin-bottom: 60px;" alt="Screen Shot 2020-04-22 at 10 13 08 AM" src="https://user-images.githubusercontent.com/1828613/79992785-f38d6900-8481-11ea-94c1-03e82217b656.png">

We can easily see that we want the `r_after_opening_container_inner` because it shows in a different spot than the other hooks on this page, above the title. But what if we were deciding between `r_after_opening_container_outer` and `r_before_opening_container_inner`?

The best thing to do is use the inspector to look at the HTML to see exactly where each of these lands in the HTML. This will help you decide which hook is best to use. Below, the hook on the page and the matching HTML are circled in red to illustrate this.

<img width="956" alt="Screen Shot 2020-04-22 at 10 18 47 AM" src="https://user-images.githubusercontent.com/1828613/79993448-c55c5900-8482-11ea-9e02-4f862c390b6c.png">


### Find the matching template part

Locate the corresponding file `r-after-opening-container-inner.php`. Notice that the file names are the same as the hook name using hyphens - instead of underscores _.

```
PHP-DEV/
   ...
   r-after-opening-body-tag.php
   r-after-opening-container-inner.php
   ...
```
## Add your HTML

In the `r-after-opening-container-inner.php` file add HTML code. Code CSS and SASS as usual in the css-Dev folder.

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

### Limit which hooks show
You probably don't want every hook to show once you've decide which hooks to use. Luckily, it's easy to limit these so that only the hooks you want to use show on the page.

Decide what hooks to use, for example `r_after_opening_container_inner`.

In [`php-dev/dev-functions.php`](https://github.com/bu-ist/responsive-child-starter/blob/develop/php-dev/dev-functions.php), find the `$hooks` array and change the value for `r_after_opening_container_inner` to `true`.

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

### Before launch

This feature is intended for development purposes only, and should not be used in production. The following must be deleted before going live:

* In **functions.php**:
  * require_once 'php-dev/dev-functions.php';
  * add_filter( 'after_setup_theme', 'dev_sections' );
  * `define( 'RESPONSIVE_ENABLE_ALL_DEV_HOOKS', true );`
* The entire `php-dev` folder