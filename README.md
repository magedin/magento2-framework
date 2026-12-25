# MagedIn Framework for Magento 2

A comprehensive framework that provides utilities, helpers, and extensions to facilitate Magento 2 development. This library offers a set of reusable components designed to standardize common tasks, improve code quality, and accelerate development across MagedIn modules.

## Features

### Module Management
- **Metadata**: Read a module's version and description from Composer or from its own `composer.json`
- **ModuleMetadataProvider**: Read the `setup_version` of a module (null when the module does not declare one)
- **Availability Checker**: Verify module dependencies and requirements

### Data Handling
- **DataObject Extensions**: Utilities for manipulating and transferring data between objects
- **Validators**: Validations for common data formats including Brazilian CPF and CNPJ (numeric and the alphanumeric format issued since July 2026)
- **Cron Expression Validator**: Accepts only what the Magento cron can run, and explains what is wrong

### Time & Date
- **DateTime Utilities**: Flexible date/time manipulation classes
- **Week/Year Handling**: Specialized classes for week and year operations

### Performance
- **Profiler**: Track execution time and memory usage with minimal overhead
- **Optimized Operations**: Efficient implementations of common operations

### UI Components
- **MetaConfigGenerator**: Standardized UI component configuration
- **Form Elements**: Reusable form elements and buttons (Back, Delete, Reset, Save) for admin interfaces
- **Version Label**: Display module version information in admin panels

### String Processing
- **Formatters**: Format strings for display and storage
- **Normalizers**: Standardize data formats (postal codes, numbers, etc.)
- **StringHelper**: Common string manipulation operations

## Installation

### Via Composer (recommended)

```bash
composer require magedin/magento2-framework
bin/magento setup:upgrade
```

### Manual Installation

1. Create the following directory: `app/code/MagedIn/Framework`
2. Download the latest version from our repository
3. Extract files to the directory you created. `registration.php` loads the classes, so no change to the store's `composer.json` is needed
4. Run the following commands:

```bash
bin/magento setup:upgrade
bin/magento cache:clean
```

In production mode, after either installation, also run `bin/magento setup:di:compile` and `bin/magento setup:static-content:deploy`.

## Usage Examples

### Using the Profiler

```php
use MagedIn\Framework\Magento2\Profiler;

// Start profiling a section
$profileId = Profiler::start('my-operation');

// Your code here
// ...

// Stop profiling and get results
Profiler::stop($profileId);
$duration = Profiler::getDuration($profileId);
$memory = Profiler::getMemory($profileId, Profiler::MEMORY_FORMAT_MB);

echo "Operation took {$duration} seconds and used {$memory}MB of memory";
```

### Getting Module Version

`Metadata` takes the Composer package name.

```php
use MagedIn\Framework\Magento2\Module\Metadata;

class MyClass
{
    private Metadata $metadata;

    public function __construct(Metadata $metadata)
    {
        $this->metadata = $metadata;
    }

    public function getModuleVersion(): string
    {
        return $this->metadata->getVersion('magedin/module-my-module');
    }
}
```

### Using DataObject Copy

```php
use MagedIn\Framework\Magento2\DataObject\Copy;
use Magento\Framework\DataObject;

class DataTransfer
{
    private Copy $copy;

    public function __construct(Copy $copy)
    {
        $this->copy = $copy;
    }

    public function transferData(DataObject $source, DataObject $target): void
    {
        $this->copy->copy(
            $source,
            $target,
            ['name', 'email', 'customer_id']
        );
    }
}
```

### Delete button in an admin form

`DeleteButton` opens the delete URL with GET by default. When the delete controller accepts only POST
(`HttpPostActionInterface`), override `isPostRequest()`, otherwise Magento answers 404 and nothing is deleted.

```php
use MagedIn\Framework\Magento2\View\Element\UiComponent\Control\Button\DeleteButton as BaseDeleteButton;

class DeleteButton extends BaseDeleteButton
{
    protected function isPostRequest(): bool
    {
        return true;
    }
}
```

### Validating a cron expression

`CronExpression` follows the Magento cron parser, which is stricter than the usual cron syntax:

- Five fields: minute, hour, day, month and weekday.
- Weekdays go from 0 (Sunday) to 6. Day 7 is refused, because Magento never runs it: `1-7` would skip Sunday.
  The only exception is `0-7`, the whole week.
- A step can be as large as the field, such as `0 */24 * * *` for a daily job. A larger one is refused, because
  Magento would run `*/90` every hour.
- `?` is refused. A single `?` makes the Magento cron run stop with an error.
- Month and weekday names are accepted, short or complete (`jan`, `january`, `mon`, `monday`).

## Module Structure

```
├── src/
│   ├── Block/              # Block classes for rendering
│   ├── DataObject/         # DataObject extensions
│   ├── DateTime/           # Date and time utilities
│   ├── Formatter/          # String and data formatters
│   ├── Helper/             # Helper classes
│   ├── Layout/             # Layout-related functionality
│   ├── Message/            # Message handling
│   ├── Model/              # Models and business logic
│   ├── Module/             # Module management
│   ├── Normalizer/         # Data normalizers
│   ├── Ui/                 # UI components
│   ├── Validator/          # Validation classes
│   ├── View/               # Admin form buttons
│   └── Profiler.php        # Performance profiling utility
├── tests/                  # Unit tests
├── composer.json           # Composer configuration
├── phpunit.xml             # PHPUnit configuration
└── registration.php        # Magento module registration
```

## Compatibility

- Magento 2.3.x, 2.4.x
- PHP 7.4 or higher

The last complete test was made in Magento 2.4.9 with PHP 8.4.

## Development

### Running Tests

The tests need the Magento classes, so run them from the root of a store that has the framework:

```bash
vendor/bin/phpunit -c dev/tests/unit/phpunit.xml.dist app/code/MagedIn/Framework/tests
```

### Coding Standards

This project follows the Magento 2 coding standard. From the root of the store:

```bash
vendor/bin/phpcs --standard=Magento2 app/code/MagedIn/Framework/src
```

## Contributing

We welcome contributions to the MagedIn Framework. Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests and ensure coding standards
5. Submit a pull request

## License

This package is licensed under the proprietary MagedIn Technology license.

## Support

For questions, issues, or support requests, please contact:

- Email: support@magedin.com
- Website: https://magedin.com

## Changelog

See the [CHANGELOG.md](CHANGELOG.md) file for a detailed changelog.
