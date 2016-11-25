### Major version (eg: 3.0)
1. `git checkout master`
2. `git checkout -b <version>`
3. `git push -u origin <version>`
4. `git checkout -b ISSUE-<version>-<issue>`
5. Make changes
6. `git push -u origin ISSUE-<version>-<issue>`
7. Create pull request from `ISSUE-<version>-<issue>` to `<version>`
8. Merge pull request
9. Repeat step 4-8 for more issues
10. Update `CHANGELOG.md`
11. Create release

### Minor version (eg: 3.1)
1. `git checkout <previous-version>`
2. `git checkout -b <version>`
3. `git push -u origin <version>`
4. `git checkout -b ISSUE-<version>-<issue>`
5. Make changes
6. `git push -u origin ISSUE-<version>-<issue>`
7. Create pull request from `ISSUE-<version>-<issue>` to `<version>`
8. Merge pull request
9. Repeat step 4-8 for more issues
10. Update `CHANGELOG.md`
11. Create release

### Patch version
1. `git checkout <version>`
2. `git checkout -b ISSUE-<version>-<issue>`
3. Make changes
4. `git push -u origin ISSUE-<version>-<issue>`
5. Create pull request from `ISSUE-<version>-<issue>` to `<version>`
6. Merge pull request
7. Repeat step 2-6 for more issues
8. Update `CHANGELOG.md`
9. Create release
