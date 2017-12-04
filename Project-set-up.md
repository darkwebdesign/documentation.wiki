### Creating repository
1. Create GitHub repository [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://github.com/organizations/darkwebdesign/repositories/new)
   * Repository name: `<repository-name>`
   * Description: `<Repository Name>`

### Initializing repository
1. Clone repository via SSH
2. Setup local repository user (if needed)
3. Add default files [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://github.com/darkwebdesign/documentation/tree/master/default-files)
4. Push changes to _master_

### Configuring services
1. Add repository to Packagist [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://packagist.org/)
2. Add Packagist webhook to GitHub (_GitHub: Settings » Integrations & services » Add service: Packagist_)
   * User: `raymondschouten`
   * Token: `<token>`
3. Test Packagist webhook (_GitHub: Settings » Integrations & services » Packagist: edit » Test service_)
4. Add repository to Travis CI [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://travis-ci.org/)
5. Add repository to Codecov [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://codecov.io/)
6. Add Codecov webhook to GitHub (_Codecov: Settings » Create New Webhook_)
7. Add repository to Code Climate [![](https://github.com/darkwebdesign/documentation/raw/master/images/icons/link.gif)](https://codeclimate.com/)
8. Add Code Climate webhook to GitHub (_GitHub: Settings » Webhooks » Add webhook_)
   * Payload URL: `https://codeclimate.com/webhooks`
   * Which events would you like to trigger this webhook: `Send me everything`

### Configuring project
1. Create GitHub project
   * Name: `<Repository Name>`
2. Add project columns
   * Backlog
   * Ready
   * In Progress
   * In Test
   * Closed

### Configuring issues
1. Add issue labels
   * Priorities:
     * ![](https://dummyimage.com/16x16/f8696b/f8696b.png) Priority: Blocker (#f8696b)
     * ![](https://dummyimage.com/16x16/fbaa77/fbaa77.png) Priority: Critical (#fbaa77)
     * ![](https://dummyimage.com/16x16/ffeb84/ffeb84.png) Priority: Major (#ffeb84)
     * ![](https://dummyimage.com/16x16/b1d580/b1d580.png) Priority: Minor (#b1d580)
     * ![](https://dummyimage.com/16x16/63be7b/63be7b.png) Priority: Trivial (#63be7b)
   * Issue types:
     * ![](https://dummyimage.com/16x16/d04437/d04437.png) Issue Type: Bug (#d04437)
     * ![](https://dummyimage.com/16x16/67ab49/67ab49.png) Issue Type: Improvement (#67ab49)
     * ![](https://dummyimage.com/16x16/67ab49/67ab49.png) Issue Type: New Feature (#67ab49)
     * ![](https://dummyimage.com/16x16/9da8b5/9da8b5.png) Issue Type: Question (#9da8b5)
     * ![](https://dummyimage.com/16x16/3b7fc4/3b7fc4.png) Issue Type: Task (#3b7fc4)
   * Resolutions:
     * ![](https://dummyimage.com/16x16/ededed/ededed.png) Resolution: Cannot Reproduce (#ededed)
     * ![](https://dummyimage.com/16x16/bfe5bf/bfe5bf.png) Resolution: Done (#bfe5bf)
     * ![](https://dummyimage.com/16x16/ededed/ededed.png) Resolution: Duplicate (#ededed)
     * ![](https://dummyimage.com/16x16/bfe5bf/bfe5bf.png) Resolution: Fixed (#bfe5bf)
     * ![](https://dummyimage.com/16x16/ededed/ededed.png) Resolution: Incomplete (#ededed)
     * ![](https://dummyimage.com/16x16/ededed/ededed.png) Resolution: Invalid (#ededed)
     * ![](https://dummyimage.com/16x16/ededed/ededed.png) Resolution: Redundant (#ededed)
     * ![](https://dummyimage.com/16x16/fad8c7/fad8c7.png) Resolution: Won't Fix (#fad8c7)
