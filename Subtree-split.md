## Subtree management
1. `git remote add symfony-<component> https://github.com/darkwebdesign/symfony-<component>.git`
2. `git subtree split --prefix=<Component> -b symfony-<component>-<subtree-version>`
3. `git push symfony-<component> symfony-<component>-<subtree-version>:<subtree-version>`
