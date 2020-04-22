## Developer: Create the repository

A developer can start a new repository for you using this repository as a template. Just click the "Use this template" button.

<img width="1028" alt="Screen Shot 2020-04-21 at 10 25 53 AM" src="https://user-images.githubusercontent.com/1828613/79877969-e0fc2c80-83ba-11ea-90c2-2139f3172a4c.png">

## Creative Director: Set up the Github Project

- [ ] Set up a [new Github Project](https://github.com/bu-ist/responsive-child-starter/wiki/Setting-up-Github-Projects) for the repository
- [ ] Update the README.md file to add any missing information and start the project

Work is now ready to begin.

## Designer: Update your theme metadata

In your new repository, you will need to update the theme metadata so that it matches your project. The designer is responsible for this task.

### Checklist
- [ ] Ensure `package.json` is filled out accurately (`name`, `version`, `description`, `contributors`, `repository`)
- [ ] Ensure your `css-dev/style.scss` is filled out accurately (`Description`, `Version`)
- [ ] Update `potFilename` from `responsive-child-starter.pot` to `theme-name.pot` in `Gruntfile.js`.
- [ ] Update `textdomain:` from `responsive-child-starter` to `theme-name` in `Gruntfile.js`.
- [ ] Update the README.md file to add any missing information
- [ ] Add a `screenshot.png` to help identify your theme under Appearance > Themes
- [ ] Run `grunt build` to compile your Sass and Javascript files
- [ ] Make sure you're pulling in the newest version of Foundation. Use the
 [newest release](https://github.com/bu-ist/responsive-foundation/releases).

### Commit and push

Tower will now recognize the additional files added to the folder. "Working Copy" should have a number next to it (roughly 20-70). When your ready to commit, click "Stage All" and type "Initial Commit" for your Commit Subject and click Commit.

Last step: Push your changes! When you're ready to release it to the world, request a deploy using the deploy workflow in the #interactive-design Slack channel.
