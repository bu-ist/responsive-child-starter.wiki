![Git Flow](https://user-images.githubusercontent.com/593434/140564776-69a408f7-2db4-45ae-921c-a63b79dcf981.png)
[Click for a larger view](https://user-images.githubusercontent.com/593434/140564776-69a408f7-2db4-45ae-921c-a63b79dcf981.png)

Interactive Design uses a simplified version of Git Flow. The diagram above provides a picture of the development workflow.

## Repository Structure

<table role="table">
<thead>
<tr>
<td colspan="3" align="center"><strong>Branches</strong></td>
</tr>
<tr>
<th></th>
<th>Purpose</th>
<th>Naming convention</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Main</strong></td>
<td>Mirrors production (live sites)</td>
<td>
<code>main</code>, <code>master</code> on older themes</td>
</tr>
<tr>
<td><strong>Develop</strong></td>
<td>Contains all in-progress work</td>
<td><code>develop</code></td>
</tr>
<tr>
<td><strong>Feature</strong></td>
<td>Where new development work happens</td>
<td><code>feature/feature-name</code></td>
</tr>
<tr>
<td><strong>Hotfix</strong></td>
<td>Fixes that need to go to live during development</td>
<td><code>hotfix/hotfix-name</code></td>
</tr>
<thead>
<tr>
<td colspan="3" align="center"><strong>Release Tags</strong></td>
</tr>
<tr>
<th></th>
<th>Purpose</th>
<th>Naming convention</th>
</tr>
</thead>
<tr>
<td><strong>Dev Release</strong></td>
<td>Shows changes on <code>www-staging</code> or <code>id-presents</code>
</td>
<td>
<code>dev-1.0.0</code>, where <code>1.0.0</code> is your version number in <code>package.json</code>
</td>
</tr>
<tr>
<td><strong>Prod Release</strong></td>
<td>Shows planned changes on live</td>
<td>
<code>1.0.0</code>, where <code>1.0.0</code> is your version number in <code>package.json</code> (no prefix)</td>
</tr>
<tr>
<td><strong>Hotfix Release</strong></td>
<td>Shows emergency changes on live</td>
<td>
<code>hf-1.0.0</code>, where <code>1.0.0</code> is your version number in <code>package.json</code>
</td>
</tr>
</tbody>
</table>

## Example Workflow

### Quick reference
* Make sure Git Flow is set up in Tower.
* Start your feature branch.
* When you are ready for code review, push changes and open a pull request on GitHub.
  * Use a draft pull request if you want to share code before it is ready to be code reviewed.
* After your code review is approved:
  * Pull and merge any changes from develop into your branch.
  * Update the version in `package.json`
  * Run `grunt version`
  * Run `grunt build`
  * Update the CHANGELOG.md with a brief summary of your changes. Use the same version as in package.json in this format: `[1.0.0]`
* Commit and push your changes, then merge your pull request once all checks pass. This will cause GitHub Actions to create a release for you.
* Go to the releases page, and find your release tag number. Request a deploy from this tag.

### Step by step, with screenshots

| Step  | Screenshot |
| ------------- | ------------- |
| Before you start working on a repository, set up Git Flow in Tower.  | <table><td>![Configure Git Flow](https://user-images.githubusercontent.com/593434/140568571-3d4cf6df-d3bb-4ef4-932d-de9c9acb3fa8.png)</td><td>![Configure Git Flow Dialogue](https://user-images.githubusercontent.com/593434/140568574-5cdfa273-e91f-4bb4-94f3-3c75e4beed88.png)</td></table> |
| Select "Start Feature" from the Git Flow button.  | ![Start a New Feature Branch](https://user-images.githubusercontent.com/593434/140568575-78a57439-3d06-464a-96dd-32d6a9ea1e42.png)  |
| Once the feature is ready for review, create a Pull Request. You can also open a draft pull request at any time. | ![Open Pull Request](https://user-images.githubusercontent.com/593434/140568576-ecf9deac-f164-443b-b663-41798034f2cf.png) |
| After your code review, bump the version just before merging. <ul><li>Update the version number in `packages.json`</li><li>Run `grunt version`</li><li>Run `grunt build`</li><li>Update `CHANGELOG.md` with a summary of the feature updates.</li><li>Commit and push your changes.</li></ul> | Screenshot in progress |
| Github Actions will kick in and check for a version bump and an entry in the changelog. | ![PR Checks for Version Bump and Changelog](https://user-images.githubusercontent.com/593434/140568578-412d8181-c064-4b86-861d-57931c867d78.png) |
| After the PR has been approved, another Github action will create a `dev-` prefixed tag based on the updated version number. | ![Releases Page](https://user-images.githubusercontent.com/593434/140568579-46a4f336-788d-4162-ae3a-67a86fbc6277.png) |

### Create a Release for Deploy

| Step  | Screenshot |
| ------------- | ------------- |
| Update `CHANGELOG.md`, bumping up the version number to the next minor version number. | For Example, if the previous feature version is `0.1.4`, this version number will be `0.2.0`. |
| Update `package.json` with the same version number.  Run `grunt version && grunt build`.  Commit and push the changes to `develop`. | **NOTE: This is the only time that a commit should be directly applied to the develop branch.** |
| Create a Pull request from `develop` to `main` | ![PR Compare](https://user-images.githubusercontent.com/593434/162248632-59b8a415-c2b1-4be5-88e6-f9a0e6df4b05.png) |
| Once the pull request has been approved, to to the Code tab, and click on `Releases` on the right sidebar.  Click on `Draft new release` | ![Draft New Release](https://user-images.githubusercontent.com/593434/162248811-cb1c5f57-f110-4c74-a8ec-134a10c37ac9.png) |
| Follow the steps. | ![Creating a Release](https://user-images.githubusercontent.com/593434/162249196-5416f348-e40c-41c8-a60a-c39f7848f56e.png) [Larger View](https://user-images.githubusercontent.com/593434/162249196-5416f348-e40c-41c8-a60a-c39f7848f56e.png)  |
| Bounce over to slack and click on the `+` button. Select `Request a deploy` | ![Request a Deploy](https://user-images.githubusercontent.com/593434/162249293-68e4f473-fac0-4db8-969d-25d61ec9a180.png) |
| Fill out the form, click submit, and someone from the Dev team will deploy. Use the tag you created in the release. | ![Request a Deploy form](https://user-images.githubusercontent.com/593434/162249431-77e84160-14e4-4aa8-b9a0-62b87b3be4bd.png) |

