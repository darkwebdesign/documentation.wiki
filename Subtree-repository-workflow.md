### Major version (eg: 3.0)
1. Create a new `<version>` branch from the `master` branch
2. Create a new `ISSUE-<issue>` branch from the `<version>` branch
3. Implement/fix issue
4. Create pull request from the `ISSUE-<issue>` branch to the `<version>` branch
5. Merge pull request
6. Repeat step 2-5 for more issues
7. Update main and component `CHANGELOG.md`
8. Subtree split the component directory to branch `<subtree-repository-name>-<subtree-version>`
9. Push the branch `<subtree-repository-name>-<subtree-version>` to the subtree repository branch `<subtree-version>`
10. Create main and component release

### Minor version (eg: 3.1)
1. Create a new `<version>` branch from the `previous-version` branch
2. Create a new `ISSUE-<issue>` branch from the `<version>` branch
3. Implement/fix issue
4. Create pull request from the `ISSUE-<issue>` branch to the `<version>` branch
5. Merge pull request
6. Repeat step 2-5 for more issues
7. Update main and component `CHANGELOG.md`
8. Subtree split the component directory to branch `<subtree-repository-name>-<subtree-version>`
9. Push the branch `<subtree-repository-name>-<subtree-version>` to the subtree repository branch `<subtree-version>`
10. Create main and component release

### Patch version
1. Create a new `ISSUE-<issue>` branch from the `<version>` branch
2. Implement/fix issue
3. Create pull request from the `ISSUE-<issue>` branch to the `<version>` branch
4. Merge pull request
5. Repeat step 1-4 for more issues
7. Update main and component `CHANGELOG.md`
8. Subtree split the component directory to branch `<subtree-repository-name>-<subtree-version>`
9. Push the branch `<subtree-repository-name>-<subtree-version>` to the subtree repository branch `<subtree-version>`
10. Create main and component release
