### Creating repository
1. Create GitHub repository [![](https://www.cst.ucf.edu/wp-content/themes/glider-child/images/icext.gif)](https://github.com/organizations/darkwebdesign/repositories/new)
   * Repository name: `<repository-name>`
   * Description: `<Repository Name>`
   * Add a license: `MIT License`
2. Add repository to Travis CI [![](https://www.cst.ucf.edu/wp-content/themes/glider-child/images/icext.gif)](https://travis-ci.org/)
3. Add repository to Codecov [![](https://www.cst.ucf.edu/wp-content/themes/glider-child/images/icext.gif)](https://codecov.io/)
4. Add Codecov webhook to GitHub (_Codecov: Settings » Create New Webhook_)
5. Add repository to Code Climate [![](https://www.cst.ucf.edu/wp-content/themes/glider-child/images/icext.gif)](https://codeclimate.com/)
6. Add Code Climate webhook to GitHub (_GitHub: Settings » Webhooks » Add webhook_)
   * Payload URL: `https://codeclimate.com/webhooks`
   * Which events would you like to trigger this webhook: `Send me everything`
7. Clone repository via SSH

### Creating package
1. Add repository to Packagist [![](https://www.cst.ucf.edu/wp-content/themes/glider-child/images/icext.gif)](https://packagist.org/)
2. Add Packagist webhook to GitHub (_GitHub: Settings » Integrations & services » Add service: Packagist_)
   * User: `raymondschouten`
   * Token: `<token>`

### Configuring project
1. Create GitHub project
   * Name: `<Repository Name>`
2. Add project columns
   * Backlog
   * Ready
   * In Progress
   * Closed

### Configuring issues
1. Add issue labels
   * Priorities:
     * Priority: Blocker (#f8696b)
     * Priority: Critical (#fbaa77)
     * Priority: Major (#ffeb84)
     * Priority: Minor (#b1d580)
     * Priority: Trivial (#63be7b)
   * Issue types:
     * Issue Type: Bug (#d04437)
     * Issue Type: Improvement (#67ab49)
     * Issue Type: New Feature (#67ab49)
     * Issue Type: Question (#9da8b5)
     * Issue Type: Task (#3b7fc4)
   * Resolutions:
     * Resolution: Cannot Reproduce (#ededed)
     * Resolution: Done (#bfe5bf)
     * Resolution: Duplicate (#ededed)
     * Resolution: Fixed (#bfe5bf)
     * Resolution: Incomplete (#ededed)
     * Resolution: Invalid (#ededed)
     * Resolution: Redundant (#ededed)
     * Resolution: Won't Fix (#fad8c7)
