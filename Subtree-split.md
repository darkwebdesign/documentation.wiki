### New subtree repository
1. Create GitHub repository [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://github.com/organizations/darkwebdesign/repositories/new)
   * Repository Name: `symfony-<component>`
   * Description: `Symfony <Component> [READ-ONLY] Subtree split of https://github.com/darkwebdesign/symfony`

### Subtree management
1. `git remote add symfony-<component> https://github.com/darkwebdesign/symfony-<component>.git`
2. `git subtree split --prefix=<Component> -b symfony-<component>-<subtree-version>`
3. `git push symfony-<component> symfony-<component>-<subtree-version>:<subtree-version>`
