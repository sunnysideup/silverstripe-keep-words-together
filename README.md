# Silverstripe Keep Words Together module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-keep-words-together.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-keep-words-together)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-keep-words-together/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-keep-words-together/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-keep-words-together/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-keep-words-together?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/keep-words-together/version)](https://packagist.org/packages/sunnysideup/keep-words-together)
[![License](https://poser.pugx.org/sunnysideup/keep-words-together/license)](https://packagist.org/packages/sunnysideup/keep-words-together)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/keep-words-together/d/monthly)](https://packagist.org/packages/sunnysideup/keep-words-together)


## TL;DR

1. In your CMS, set the words that need to be kept together.

2. In your templates - make sure it happens

```ss
$Content.KeepWordsTogether Or $AnotherContent.KeepWordsTogether
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/keep-words-together
```

### Configuration



In the `_config` folder you will find the `keep-words-together.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `keep-words-together.yml.example` files into your
`mysite/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
  2. remove the .example extension,
  3. delete the lines you do not care about, and
  4. adjust the configurations that you would like to use.


## Contributing



We welcome any contributions. See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance



You can pay us to create an improved / adapted version of this module for your own projects.  Please contact us if you like to find out more: [www.sunnysideup.co.nz](http://www.sunnysideup.co.nz).  For exmaple, we can write tests for this module.  

## Author



Sunny Side Up Ltd.


## Care to see more modules?

To find other modules, please visit [ssmods.com](http://ssmods.com/).
