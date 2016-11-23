### Creating repository
1. Create GitHub repository [![](http://www.ibm.com/support/knowledgecenter/SS6RHZ_1.1.2.1/com.ibm.rational.pe.publishing.doc/images/tool_hyperlink.gif)](https://github.com/organizations/darkwebdesign/repositories/new)
   * Repository name: `<repository-name>`
   * Description: `<Repository Name>`
   * Add a license: `MIT License`
2. Add repository to Travis CI [![](http://www.ibm.com/support/knowledgecenter/SS6RHZ_1.1.2.1/com.ibm.rational.pe.publishing.doc/images/tool_hyperlink.gif)](https://travis-ci.org/)
3. Add repository to Codecov [![](http://www.ibm.com/support/knowledgecenter/SS6RHZ_1.1.2.1/com.ibm.rational.pe.publishing.doc/images/tool_hyperlink.gif)](https://codecov.io/)
4. Add Codecov webhook to GitHub (_Codecov: Settings » Create New Webhook_)
5. Add repository to Code Climate [![](http://www.ibm.com/support/knowledgecenter/SS6RHZ_1.1.2.1/com.ibm.rational.pe.publishing.doc/images/tool_hyperlink.gif)](https://codeclimate.com/)
6. Add Code Climate webhook to GitHub (_GitHub: Settings » Webhooks » Add webhook_)
   * Payload URL: `https://codeclimate.com/webhooks`
   * Which events would you like to trigger this webhook: `Send me everything`
7. Clone repository via SSH

### Creating package
1. Add repository to Packagist [![](http://www.ibm.com/support/knowledgecenter/SS6RHZ_1.1.2.1/com.ibm.rational.pe.publishing.doc/images/tool_hyperlink.gif)](https://packagist.org/)
2. Add Packagist webhook to GitHub (_GitHub: Settings » Integrations & services » Add service: Packagist_)
   * User: `raymondschouten`
   * Token: `<token>`
