### Major version (eg: 3.0)
1. `git checkout master`
2. `git checkout -b <version>`
3. `git push -u origin <version>`
4. `git checkout -b ISSUE-<issue>`
5. Make changes
6. Create pull request from `ISSUE-<issue>` to `<version>`
7. Merge pull request
8. Update `CHANGELOG.md`
9. Create release

### Minor version (eg: 3.1)
1. `git checkout <previous-version>`
2. `git checkout -b <version>`
3. `git push -u origin <version>`

### Patch version
