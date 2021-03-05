## Creating new versions

We use `yarn version` for updating the version and adding the git tag. A push to origin will trigger the github workflow that will publish a new release.

## Prereleases

`yarn version` support creating prerelease versions. For example `yarn version --prepatch` will increment the patch version number and append a prerelease number. To keep the main version and only increment the prerelease number, use `yarn version --prerelease`

## References

- https://classic.yarnpkg.com/en/docs/cli/version/