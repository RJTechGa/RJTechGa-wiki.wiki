# Manage Repositories

- [Manage Repositories](#manage-repositories)
  - [Tags and releases](#tags-and-releases)
  - [Adding a new feature](#adding-a-new-feature)


## Tags and releases

- Use the Semantic Versioning Standard `x.y.z` (major.minor.revision).
  - Major: All the services with the same major version are compatible
  - Minor: Includes new features remaining compatible
  - Revision: Bug Fix
  - 0.1.0 is the first version.
  - Major version 0 is the pre-release 
  - For example Frontend `1.2.3` is compatible with Backend `1.5.6`

## Adding a new feature

- Assign the new feature in the canvas of the `Project`
- For a new feature create a new branch with the name of the feature
- Commit all the changes
- Make a pull request to the `main` branch
- When the new pull request is accepted, delete the branch created 