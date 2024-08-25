# Branching Strategy

This document outlines the branching strategy and naming conventions to be followed in this project.

## Branch Prefixes

- `feature`: For new features
- `bug`: For fixing bugs
- `hotfix`: For critical fixes
- `enhancement`: For improvements to existing features
- `refactor`: For code refactoring
- `docs`: For documentation updates
- `test`: For adding or updating tests
- `chore`: For tasks not related to the application code (e.g., dependency updates)
- `perf`: For performance improvements
- `style`: For code style changes

## Naming Convention

Branches should be named with the format: `<developer>/<prefix>/<shortdescription>`

## Example

- `mikhail/feature/add-authentication`
- `alice/bug/fix-login-issue`
- `bob/hotfix/resolve-database-error`


## To Create a Branch

All branches should be created from the dev branch. This ensures that new work is based on the latest development code. <br />
Please use the Issues page on GitHub (see pictures below).

![Issues Page](https://github.com/Alt-Org/Altzone-WebPages/blob/main/images/picture1234.PNG)


![Issues Page](https://github.com/Alt-Org/Altzone-WebPages/blob/main/images/picture12345.PNG)

![Issues Page](https://github.com/Alt-Org/Altzone-WebPages/blob/main/images/picture123.PNG)



## Pull Request
When the task is done please make a pull request to the "dev" branch  (see picture below).


![Pull request Page](https://github.com/Alt-Org/Altzone-WebPages/blob/main/images/picture21.PNG)

### Pull Request Title and Description

- **Title:** The pull request title should follow the branch naming format and briefly describe the purpose of the changes.
  
  **Example:** `mikhail/feature/add-authentication`

- **Description:**
  - Start the description with `Fixes #issue_number` to automatically close the related issue when the pull request is merged.
  - Provide a clear and concise explanation of what the pull request does, including any important details that reviewers should be aware of.


## Notes
- Do not do multiple things in a single branch.