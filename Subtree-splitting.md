### New subtree repository
1. Create GitHub repository [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://github.com/organizations/darkwebdesign/repositories/new)
   * Repository Name: `symfony-<component>`
   * Description: `Symfony <Component> [READ-ONLY] Subtree split of https://github.com/darkwebdesign/symfony`

### Subtree management
1. `git remote add <subtree-repository-name> https://github.com/darkwebdesign/<subtree-repository-name>.git`
2. `git subtree split --prefix=<directory> -b <subtree-repository-name>-<subtree-version>`
3. `git push <subtree-repository-name> <subtree-repository-name>-<subtree-version>:<subtree-version>`
