### Major version (eg: 3.0)
1. Create a new release milestone
2. Create a new `<version>` branch from the `master` branch
3. Create a new `ISSUE-<issue>` branch from the `<version>` branch
4. Implement/fix issue
5. Create pull request from the `ISSUE-<issue>` branch to the `<version>` branch
6. Merge pull request
7. Repeat step 3-6 for more issues
8. Update main and component `README.md` (badges, documentation link)
9. Update main and component `CHANGELOG.md`
10. Update main `composer.json` ("replace" section)
11. Subtree split the component directory to branch `<subtree-repository-name>-<subtree-version>`
12. Push the branch `<subtree-repository-name>-<subtree-version>` to the subtree repository branch `<subtree-version>`
13. Create main and component release

### Minor version (eg: 3.1)
1. Create a new release milestone
2. Create a new `<version>` branch from the `<previous-version>` branch
3. Create a new `ISSUE-<issue>` branch from the `<version>` branch
4. Implement/fix issue
5. Create pull request from the `ISSUE-<issue>` branch to the `<version>` branch
6. Merge pull request
7. Repeat step 3-6 for more issues
8. Update main and component `README.md` (badges, documentation link)
9. Update main and component `CHANGELOG.md`
10. Update main `composer.json` ("replace" section)
11. Subtree split the component directory to branch `<subtree-repository-name>-<subtree-version>`
12. Push the branch `<subtree-repository-name>-<subtree-version>` to the subtree repository branch `<subtree-version>`
13. Create main and component release

### Patch version
1. Create a new release milestone
2. Create a new `ISSUE-<issue>` branch from the `<version>` branch
3. Implement/fix issue
4. Create pull request from the `ISSUE-<issue>` branch to the `<version>` branch
5. Merge pull request
6. Repeat step 2-5 for more issues
7. Update main and component `README.md` (badges, documentation link)
8. Update main and component `CHANGELOG.md`
9. Update main `composer.json` ("replace" section)
10. Subtree split the component directory to branch `<subtree-repository-name>-<subtree-version>`
11. Push the branch `<subtree-repository-name>-<subtree-version>` to the subtree repository branch `<subtree-version>`
12. Create main and component release
