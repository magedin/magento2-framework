# MagedIn Framework for Magento 2

Sales text for the product page. It is based on version 1.5.0: its code, documentation and tests. Prices, support terms and license terms are not here: they are defined on the website.

## Name and promise

- Name on the sales page: **MagedIn Framework for Magento 2**
- SKU: None. It is not sold alone.
- Module name: None, it is a library (namespace `MagedIn\Framework\Magento2`)
- Composer package: `magedin/magento2-framework`
- Promise: **The shared code of the MagedIn extensions, in one library.**

## The problem and who has it

Extensions repeat the same small tasks, such as reading dates, checking documents and building admin buttons. Written many times, each copy has its own defects.

- Every store with a MagedIn extension that uses it. Composer installs it together with them.
- Developers who write extensions for Magento 2.

## Features and benefits

- Validators, including the Brazilian CPF and CNPJ, also in the alphanumeric format of CNPJ.
- A validator of cron expressions that accepts only what the Magento cron can run.
- Tools for dates, weeks, texts, postcodes and numbers.
- Buttons and settings for admin forms.
- Tools to copy data between objects and to read the version of a module.
- A profiler that measures time and memory.

## How it works

1. Composer installs the library with the extension that needs it.
2. The extension uses its classes. There is nothing to configure.

## Settings and defaults

There are no settings.

## What people see

**Customer:** Nothing.

**Admin:** Nothing of its own.

## Luma and Hyvä

Works with any theme.

## Requirements and tested versions

- PHP 7.4 or newer. The README lists Magento 2.3 and 2.4.

Tested: Magento Open Source 2.4.9 and 2.4.8-p5 with PHP 8.4, and 2.4.7-p10 with PHP 8.3.

Not tested: PHP 7.4 in a complete store, Magento 2.3, Adobe Commerce.

## Installation and update

```
composer require magedin/magento2-framework
bin/magento setup:upgrade
bin/magento cache:clean
```

In production mode, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy` before cleaning the cache.

Nothing else to know before an update.

## Limits

- It does nothing alone. It is code for other extensions.

## Questions and answers

**Do I need to install it by hand?** No. Composer installs it with the extensions that need it.

## SEO

Not applicable. This library has no product page.

## What changed in 1.5.0

- See `CHANGELOG.md`.
