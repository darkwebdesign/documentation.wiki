## New component repository
* https://github.com/organizations/darkwebdesign/repositories/new
* Repository Name: `symfony-<component>`
* Description: `Symfony <Component> [READ-ONLY] Subtree split of https://github.com/darkwebdesign/symfony`

## Subtree management
1. `git remote add symfony-<component> https://github.com/darkwebdesign/symfony-<component>.git`
2. `git subtree split --prefix=<Component> -b symfony-<component>-<subtree-version>`
3. `git push symfony-<component> symfony-<component>-<subtree-version>:<subtree-version>`

## Change flow
1. `git checkout master`
2. `git checkout -b <version>`
3. Make changes
4. `git push -u origin <version>`
5. `git subtree split --prefix=<Component> -b symfony-<component>-<subtree-version>`
6. `git push symfony-<component> symfony-<component>-<subtree-version>:<subtree-version>`
7. Repeat step #5 and #6 for all other components

## Merge flow
1. `git checkout master`
2. `git pull origin <version>`
3. `git push origin master`
4. `git subtree split --prefix=<Component> -b symfony-<component>-master`
5. `git push symfony-<component> symfony-<component>-master:master`
6. Repeat step #5 and #6 for all other components
7. Create release on version branch
8. Repeat step #7 for all _affected_ components
