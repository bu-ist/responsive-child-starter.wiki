**Before you start, you should be familiar with:**

- [ ] [Wordpress Javascript Coding Standards](https://make.wordpress.org/core/handbook/best-practices/coding-standards/javascript/)
- [ ] [/cdn/](http://developer.bu.edu/webteam/developer/common-static-assets/)

---

**In this article, we'll cover:**
- [How to choose where to work](#first-the-golden-rule)
	- [Global Scripts](#work-in-the-js-dev-folder-for-global-scripts)
	- [Specialized and Vendor Scripts](#work-in-the-js-folder-for-specialized-scripts)
- [Why you can't work in scripts.js directly](#im-saving-and-my-work-keeps-disappearing-d)
- [Properly adding your scripts to Wordpress](#adding-your-scripts-to-wordpress)
	- [Always use RESPONSIVE_THEME_VERSION](#use-wp_register_script-wp_enqueue_script-and-responsive_theme_version)

---

#First: the golden rule

Never work in `js/scripts.js` or `js/scripts.min.js` directly. [Here's a brief explanation why.](#im-saving-and-my-work-keeps-disappearing-d)

Now that we have that out of the way...

##Does your script need to apply to the entire site?

**Is your script a global script, or one that only applies in certain situations?**
Your first step should always be to determine where the script will be used on your site. Do you need the script to run on the *entire* site? Do you only need it for a certain page template? Maybe your script only applies to a certain shortcode. Wordpress gives you ways to tell it when and where to use scripts, but you at least need to know from the get go whether or not your script should apply to every page on the site. This will determine how you structure your theme's Javascript.

**Is your script a vendor script or plugin?**

Vendor scripts and plugin scripts should live in the `js/vendor` folder. Grunt will take care of minification for you, so there is no need to get the minified script unless it's easier for you.

###Work in the `js-dev` folder for global scripts

For any scripts that need to apply to the whole site, you can give them their own JS file in `js-dev`. When you save, Grunt will look in that folder and automatically combine all the script files in `js-dev`, outputting them to a single `scripts.js` and `scripts.js.min`. This script file is used across your entire Wordpress site, which is why it's important to think carefully about what goes in here so you don't weigh pages down with scripts that don't need to be there all the time.

###Work in the `js` folder for specialized scripts

Unlike `scripts.js` above, anything you add in the `js` folder is going to be your responsibility. You'll need to tell Wordpress it exists with [`wp_register_script`](https://codex.wordpress.org/Function_Reference/wp_register_script) and where to put it with [`wp_enqueue_script`](https://codex.wordpress.org/Function_Reference/wp_enqueue_script). You can pick and choose what page templates to use it on or even which shortcodes should cause the script to show up. This folder also contains a `vendor` folder, which you'll want to use to keep any special plugins or vendor scripts you're using for a site in (just don't forget to check [/cdn/](http://developer.bu.edu/webteam/developer/common-static-assets/) to make sure we aren't already hosting your favorite plugin).

Grunt will automatically minify each individual file in this folder, so there's no need to minify on your own if you don't want to. It will not combine these files like `js-dev` does.

###I'm saving and my work keeps disappearing?! `D:`

Were you working on `js/scripts.js`? Remember that every time you save, Grunt runs and combines everything in the `js-dev` folder into the `js/scripts.js` file. That means every time you save, your work will be overwritten by Grunt.

**Never work directly in `js/scripts.js`.** It is a recipe for heartache.

#Adding your scripts to Wordpress

Let's start with things you aren't allowed to do:

- **Never directly paste a `<script>` tag in ANY template or PHP file**
- **Never use a function to `echo` a `<script>` tag in ANY template or PHP file**

That bears saying again: NEVER. You will be told to fix it in code review. Why?

Many, many people work on Wordpress itself, and many people will work on your theme now and in the future. And of those many many people, it's very likely that someone is going to have the same thought as you, and try to use the same plugin or script as you did. Now, if we all just pasted and echoed our script tags willy nilly, we'd be stepping all over each other's toes, including the same libraries multiple times over, and causing plugin conflicts like no tomorrow. To make matters worse, when you include your scripts this way, you have no way of nudging your users' browser that there's a new version on the server, causing you awful caching issues. Fortunately, there is a better way.

###Use `wp_register_script`, `wp_enqueue_script`, and `RESPONSIVE_THEME_VERSION`

[`wp_register_script`](https://codex.wordpress.org/Function_Reference/wp_register_script), [`wp_enqueue_script`](https://codex.wordpress.org/Function_Reference/wp_enqueue_script), and [`RESPONSIVE_THEME_VERSION`](https://github.com/bu-ist/responsive-framework/wiki/PHP-Constants#responsive_theme_version) give you a safe way of telling Wordpress a script exists, where it should be put on the page, and what version of the script you're serving to users. As long as the user's browser has downloaded the new HTML, it will also see the new script version number from `RESPONSIVE_THEME_VERSION` - telling the browser it needs to download the new script. This avoids the nasty situation where you make a major change to a theme's markup, but the browser doesn't realize there are new assets to go with it and the whole thing breaks.

The same concept applies to CSS stylesheets. You'll want to add any additional stylesheets in the same way, using [`wp_enqueue_style`](https://codex.wordpress.org/Function_Reference/wp_enqueue_style) and passing `RESPONSIVE_THEME_VERSION` as your version number.

**Whether using [`wp_register_script`](https://codex.wordpress.org/Function_Reference/wp_register_script) or [`wp_enqueue_script`](https://codex.wordpress.org/Function_Reference/wp_enqueue_script), always pass [`RESPONSIVE_THEME_VERSION`](https://github.com/bu-ist/responsive-framework/wiki/PHP-Constants#responsive_theme_version) as your version number.**