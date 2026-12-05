# Silverstripe Elemental Switch Tabs module
[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-elemental-switch-tabs.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-elemental-switch-tabs)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-elemental-switch-tabs/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-elemental-switch-tabs/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-elemental-switch-tabs/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-elemental-switch-tabs?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/elemental-switch-tabs/version)](https://packagist.org/packages/sunnysideup/elemental-switch-tabs)
[![License](https://poser.pugx.org/sunnysideup/elemental-switch-tabs/license)](https://packagist.org/packages/sunnysideup/elemental-switch-tabs)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/elemental-switch-tabs/d/monthly)](https://packagist.org/packages/sunnysideup/elemental-switch-tabs)


## TL;DR

Use like this:

```php

public function getCMSFields()
{
    $fields = parent::getCMSFields();
    $fields->addFieldToTab('Root.Main', $this->getLinksField('MyOtherTab', 'Please open MyOtherTab for more content editings'));
}
```


## Requirements



See [composer.json](composer.json) for details


### Suggested Modules



See [composer.json](composer.json) for details


## Installation


```
composer require sunnysideup/elemental-switch-tabs
```

### Configuration



In the `_config` folder you will find the `elemental-switch-tabs.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

  1. copy these `elemental-switch-tabs.yml.example` files into your
`app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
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
