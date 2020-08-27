## Procedures

### Feature, Regular Bugfix

* open a new branch from `master` branch.
* make commits with required changes,
* open pull request back to `master` branch.
* see further steps on "General pull request".

### Critical Bugfix (immediate release)

* open a new branch from `release` branch.
* make commits with changes to fix the issue,
* bump new package version (check "Versioning" section),
* open pull request back to `release` branch.
* see further steps on "General pull request".

### Release

A regular release is performed after the end of Sprint (e.g. every two weeks).

* checkout `master` branch,
* bump the package version (check "Versioning" section),
* open a pull request from `master` branch to `release` branch.
* see further steps on "General pull request".

### General pull request

* after creating pull request, several checks need to pass:

1. at least one reviewer must approve it,
2. there must be no conflits with the branch it's merging to, and
3. Lint & test job (Github Action) must pass.

* after all checks pass, administrator will merge the PR.

### Versioning

The package version must be raised every time before merging into `release` branch. Once,
when the code is being pushed in `release` branch, it will trigger deployment procedure of 
that particular version.

Version numbers looks like this: 

`<breaking>.<feature>.<fix>` (e.g. `2.9.1`)

* raise `breaking` version number part when newly added code will cause one or more breaking changes.
* raise `feature` version number part when newly added code introduces one or more new features to the application, and will not cause any breaking changes.
* raise `fix` version number part when newly added code will fix one or more bugs, will not introduce any new features, and will not cause any breaking changes.

## GitHub Actions

### Pull request

After making a pull request or modifying code of any existing pull request, the action must:

* run linter,
* run tests.

### Push to `master` branch

After pushing to `master` branch, the action must:

* run linter,
* run tests,
* build Docker image with `alpha` tag,
* push Docker image to Docker Hub.

### Push to `release` branch

After pushing to `release` branch, the action must:

* run linter,
* run tests,
* build Docker image with current version (e.g. `1.3.0`) and `latest` tags,
* push Docker images to Docker Hub,
* merge master branch to feature branch.
