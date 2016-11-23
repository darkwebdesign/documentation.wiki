### .codeclimate.yml
```
engines:
    duplication:
        enabled: true
        config:
            languages:
                php:
    markdownlint:
        enabled: true
    phpcodesniffer:
        enabled: true
    phpmd:
        enabled: true

ratings:
    paths:
        - "**.md"
        - "**.php"
```

### .gitignore
```
/.idea/
/build/
/composer.lock
/vendor/
```

### .travis.yml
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
```

### composer.json
```
{
    "name": "darkwebdesign/<repository-name>",
    "type": "library",
    "description": "<Repository Name>",
    "keywords": [],
    "homepage": "http://www.darkwebdesign.nl/",
    "license": "MIT",
    "authors": [
        {"name": "Raymond Schouten"}
    ],
    "require": {
        "php": "^5.3.3"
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
    }
}
```

### phpunit.xml.dist
```
<?xml version="1.0" encoding="UTF-8"?>
 
<phpunit backupGlobals="false"
         backupStaticAttributes="false"
         bootstrap="vendor/autoload.php"
         colors="true"
         convertErrorsToExceptions="true"
         convertNoticesToExceptions="true"
         convertWarningsToExceptions="true"
         processIsolation="false"
         stopOnFailure="false"
         syntaxCheck="false"
>
 
    <testsuites>
        <testsuite name="DarkWeb Design <Repository Name> Test Suite">
            <directory>tests</directory>
        </testsuite>
    </testsuites>
 
    <filter>
        <whitelist>
            <directory>lib</directory>
        </whitelist>
    </filter>
 
    <logging>
        <log type="coverage-html" target="build/coverage" />
        <log type="coverage-clover" target="build/logs/clover.xml" />
        <log type="coverage-text" target="php://stdout" />
    </logging>
 
</phpunit>
```

### README.md
```
# <Repository Name>
 
[![Latest Stable Version](https://poser.pugx.org/darkwebdesign/<repository-name>/v/stable?format=flat)](https://packagist.org/packages/darkwebdesign/<repository-name>)
[![Total Downloads](https://poser.pugx.org/darkwebdesign/<repository-name>/downloads?format=flat)](https://packagist.org/packages/darkwebdesign/<repository-name>)
[![License](https://poser.pugx.org/darkwebdesign/<repository-name>/license?format=flat)](https://packagist.org/packages/darkwebdesign/<repository-name>)
 
[![Build Status](https://travis-ci.org/darkwebdesign/<repository-name>.svg?branch=master)](https://travis-ci.org/darkwebdesign/<repository-name>?branch=master)
[![Coverage Status](https://codecov.io/gh/darkwebdesign/<repository-name>/branch/master/graph/badge.svg)](https://codecov.io/gh/darkwebdesign/<repository-name>)
[![Minimum PHP Version](https://img.shields.io/badge/php-%3E%3D%205.3-blue.svg)](https://php.net/)
[![Minimum Symfony Version](https://img.shields.io/badge/symfony-%3E%3D%202.3-green.svg)](https://symfony.com/)
 
<Description>.
 
Learn more about it in its [documentation](https://github.com/darkwebdesign/<repository-name>/wiki).
 
### Features
 
- <Feature>.
 
### Installing via Composer
 
\```bash
composer require darkwebdesign/<repository-name>
\```
 
\```bash
composer install
\```
 
### License
 
<Repository Name> is licensed under the MIT License - see the `LICENSE` file for details.
```