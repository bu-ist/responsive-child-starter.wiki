Launching Soon!

# Overview
The Responsive Child Starter theme now has built in section files for each action hook to help getting started in development.

Here is is an example [http://responsi.cms-devl.bu.edu/hooks/](http://responsi.cms-devl.bu.edu/hooks/) site that shows most locations where it is possible to inject content.

Keep in mind that the Responsive Framework is consistently under development so for the true source of truth see the [GitHub Repo](https://github.com/bu-ist/responsive-framework/).

Once you get used to seeing how these hooks work, the best source is always to look directly at the [GitHub Repo](https://github.com/bu-ist/responsive-framework/).

## Usage
To use these hooks follow the process for creating a new child theme in the README.md file.

Decide what hook to use, for example `r_after_opening_container_inner`.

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

### Notes:

- If the action hooks are not showing on the example site, please ask a developer to upload the responsive-child-starter theme and change the value of each hook in the $hooks array to true.
- If you see hooks that are missing please ask a developer to update the responsive-child-starter theme with the new hooks.
- If you see the need for a new hook, please see if there is an existing issue or add a new issue on the GitHub repo. https://github.com/bu-ist/responsive-framework/issues
- All action hooks are turned off by default in the responsive-child-starter theme. Turn on only the hooks required.
- If you want to see all action hooks in place while developing a child theme, change all the value to true for each hook in the $hooks array.
- The example site has styling on the sections inserted via the hooks. There is no default styling for the sections in the child starter. It is up to the designer to locate and style the sections appropriately.

### Using PHP-DEV templates

This starter theme has been setup with a section for every action hook, and an
add_action to activate every action hook in responsive-framework.
The intent is to provide a quick and easy way for designers to add HTML and CSS
code as it will appear on the eventual live site.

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