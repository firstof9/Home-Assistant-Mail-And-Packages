# Contribution guidelines

Contributing to this project should be as easy and transparent as possible, whether it's:

- Reporting a bug
- Discussing the current state of the code
- Submitting a fix
- Proposing new features

## Github is used for everything

Github is used to host code, to track issues and feature requests, as well as accept pull requests.

Pull requests are the best way to propose changes to the codebase.

1. Fork the repo and create your branch from `dev`.
2. If you've changed something, update the documentation.
3. Make sure your code lints (using black).
4. Test you contribution.
5. Open your pull request against `dev` using a Conventional Commit title (for example, `fix(imap): handle incomplete responses`).

## Branches and releases

- `dev` is the integration branch for new features, fixes, tests, and documentation. Contributor PRs normally target this branch.
- `master` is the protected default branch and should track the latest stable release.
- Beta releases are tagged from a tested commit on `dev` and marked as pre-releases on GitHub. They do not need to be merged into `master`.

### Publishing a stable release (maintainers)

1. Choose the tested release candidate on `dev` and confirm the relevant CI and validation checks are passing.
2. Open a release promotion PR from the tested `dev` commit to `master` (use a release branch at that commit if `dev` has moved on). Resolve any branch-specific conflicts without dropping changes or rewriting history. Obtain the required review and wait for the checks to pass.
3. Merge the promotion PR using a history-preserving merge commit rather than squashing the development history.
4. Create the stable version tag (for example, `0.6.13`) at the approved commit on `master` and publish the GitHub release, using the release notes prepared by Release Drafter. The existing [release workflow](.github/workflows/release.yaml) builds the ZIP from that tag; verify the published asset and version before announcing it.
5. Keep the branches in sync: if a release merge required changes unique to `master`, reconcile those changes into `dev` through a reviewed PR. Follow the same process for any exceptional stable-branch hotfix.

Repeat this promotion for each stable release so the default branch, documentation, and released code remain aligned. Do not move existing release tags or bypass branch protection. Only maintainers publish releases.

## Any contributions you make will be under the MIT Software License

In short, when you submit code changes, your submissions are understood to be under the same [MIT License](http://choosealicense.com/licenses/mit/) that covers the project. Feel free to contact the maintainers if that's a concern.

## Report bugs using Github's [issues](../../issues)

GitHub issues are used to track public bugs.
Report a bug by [opening a new issue](../../issues/new/choose); it's that easy!

## Write bug reports with detail, background, and sample code

**Great Bug Reports** tend to have:

- A quick summary and/or background
- Steps to reproduce
  - Be specific!
  - Give sample code if you can.
- What you expected would happen
- What actually happens
- Notes (possibly including why you think this might be happening, or stuff you tried that didn't work)

People *love* thorough bug reports. I'm not even kidding.

## Use a Consistent Coding Style

Use [black](https://github.com/ambv/black) to make sure the code follows the style.

## License

By contributing, you agree that your contributions will be licensed under its MIT License.
