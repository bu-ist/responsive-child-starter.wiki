![Git Flow](https://user-images.githubusercontent.com/593434/140564776-69a408f7-2db4-45ae-921c-a63b79dcf981.png)
[Click for a larger view](https://user-images.githubusercontent.com/593434/140564776-69a408f7-2db4-45ae-921c-a63b79dcf981.png)

Interactive Design uses a simplified version of Git Flow. The diagram above provides a picture of the development workflow.

### Repository Structure

**main**

- Mirrors the live site on https://www.bu.edu.
- Merges into main only happens from hotfixes and deploy releases from develop.
- Release tags have no prefix.

**develop**

- Active development branches from here.
- Features are branched from here and deployment to staging or id-presents are performed from the tagged releases from this branch.
- Release tags are prefixed `dev-`.

**hotfix**

- Branches off from main.
- Only needed when a serious issue has occured on the live site.
- Release tags are prefixed `hf-`.

**feature**

- Active development occures on these branches.
- Pull Requests are created to merge back in to develop.
  - Version numbers must be updated.
  - Changelog must be populated.

### Example Workflow

- Before you start working on a repository, set up Git Flow in Tower
  - ![Configure Git Flow](https://user-images.githubusercontent.com/593434/140568571-3d4cf6df-d3bb-4ef4-932d-de9c9acb3fa8.png)
  - ![Configure Git Flow Dialogue](https://user-images.githubusercontent.com/593434/140568574-5cdfa273-e91f-4bb4-94f3-3c75e4beed88.png)
- Select "Start Feature" from the Git Flow button
  - ![Start a New Feature Branch](https://user-images.githubusercontent.com/593434/140568575-78a57439-3d06-464a-96dd-32d6a9ea1e42.png)
- Once the feature is ready to be merged back into the develop branch, create a Pull Request.
  - Update the version number in `packages.json` and run `grunt version`.
  - Update `CHANGELOG.md` with a summary of the feature updates.
    - Example changelog:
```
## [0.0.6]

- Updated the yaml
- Made useless function

## [0.0.5]
```
  - ![Open Pull Request](https://user-images.githubusercontent.com/593434/140568576-ecf9deac-f164-443b-b663-41798034f2cf.png)
  - Github Actions will kick in and check for a version bump and an entry in the changelog.
    - ![PR Checks for Version Bump and Changelog](https://user-images.githubusercontent.com/593434/140568578-412d8181-c064-4b86-861d-57931c867d78.png)
  - After the PR has been approved, another Github action will create a `dev-` prefixed tag based on the updated version number.
![Releases Page](https://user-images.githubusercontent.com/593434/140568579-46a4f336-788d-4162-ae3a-67a86fbc6277.png)
