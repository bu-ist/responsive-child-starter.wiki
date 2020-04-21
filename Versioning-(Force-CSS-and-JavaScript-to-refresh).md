## Force CSS/JS to refresh

You can force your CSS and Javascript to refresh in your theme by updating your
theme version. When you update your theme version, the framework uses a process
called cache busting to make sure browsers know there is a new version of the
CSS and Javascript available.

You'll need to update the theme version in two places: `functions.php` and `package.json`.

### Update the version number

In [`package.json`](https://github.com/bu-ist/responsive-child-starter/blob/master/package.json#L3),
increment the version number appropriately. For this example, we'll assume
we're making a minor update from the first big release of the theme. That means
we'll be going from `1.0.0` to `1.0.1`. (You can learn more about version
number guidelines [here](http://semver.org/)).

```json
"version": "1.0.1",
```

### Regenerate assets

We'll need to run the `grunt version` command after updating these files so
that the new version number is applied to the CSS, Javascript, and your
`functions.php` file. This is what will tell browsers that there is a new
version available for download.

1. Run the `grunt version` command
1. Regenerate your static assets (`grunt build`)

This will make sure the version change propogates to `functions.php` and `css-dev/style.scss`.