.gitignore
```
/.idea/
/build/
/composer.lock
/vendor/
```

.travis.yml
```
language: php
 
php:
    - '5.4'
    - '5.5'
    - '5.6'
 
install:
    - composer install
 
script:
    - vendor/bin/phpunit
 
after_success:
    - bash <(curl -s https://codecov.io/bash) -f build/logs/clover.xml
    - vendor/bin/test-reporter
 
addons:
    code_climate:
        repo_token: 6442c5fb6d51d0cf11bab49d2750a6f6bf6071402a0c7697d800847e89e5e333
```

composer.json
```
{
    "name": "darkwebdesign/symfony-validation-constraints",
    "type": "library",
    "description": "Symfony Validation Constraints",
    "keywords": ["constraints", "symfony", "validation"],
    "homepage": "http://www.darkwebdesign.nl/",
    "license": "MIT",
    "authors": [
        {"name": "Raymond Schouten"}
    ],
    "require": {
        "php": "^5.3.3",
        "symfony/form": "^2.3.33"
    },
    "require-dev": {
        "phpunit/phpunit": "^4.8",
        "codeclimate/php-test-reporter": "^0.3.2"
    },
    "autoload": {
        "psr-0": {
            "DarkWebDesign": "lib"
        }
    },
    "autoload-dev": {
        "psr-0": {
            "DarkWebDesign": "tests"
        }
    },
    "suggest": {
        "darkwebdesign/doctrine-advanced-entity-repository": "Allows you getting more out of your entity repositories",
        "darkwebdesign/symfony-data-transformers": "Enriches your application with more data transformers"
    }
}
```