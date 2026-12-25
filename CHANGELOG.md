# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.5.0] - 2026-12-25

### Added

- `DeleteButton::isPostRequest()`: a form can delete through a controller that accepts only POST. The default is still GET.
- The CNPJ validator and normalizer accept the alphanumeric format, issued since July 2026.
- The cron validator accepts complete month and weekday names, such as `january` and `monday`, and lists with `*`.

### Fixed

- **Admin buttons**: the texts and addresses of the Back and Delete buttons are escaped. An apostrophe in a translation disabled the button.
- **Cron validator**: refuses schedules that Magento cannot run as written, such as `?`, weekday 7 and steps larger than the field (`*/90`). One schedule with `?` made `cron:run` stop with an error.
- **Settings pages** no longer stop with an error when a package is unknown or `composer.lock` is missing.
- **Compatibility**: no fatal error in a store without the Bundle or Downloadable modules, and no function that exists only in PHP 8.
- **Installation**: a manual copy to `app/code` works without changing `composer.json`, and a copy in both `vendor` and `app/code` no longer stops Magento.
- **Locators** return the requested record when another one is in the registry, and log real errors.
- **Messages**: a unique message is no longer repeated.
- **Dates**: the date classes accept immutable dates and explain invalid ones.
- **Profiler** no longer adds the memory used before the measure.
- **StringHelper** supports accented letters.

### Changed

- The PHP extensions and Magento packages that the code uses are declared in `composer.json`.
- `MetaConfigGenerator` replaces `MataConfigGenerator`, a typo. The old name still works and is deprecated.
- The tests are no longer part of the package.

## [1.4.1] - 2026-07-07

### Fixed
- **PHP 8.4 Compatibility**: Added explicit nullable type hints (`?type`) to parameters that relied on implicit nullability, which is deprecated as of PHP 8.4:
  - `Block\Form\Element\VersionLabel::__construct()` - `$packageName` parameter
  - `Model\Locator\AbstractLocator::resolveId()` and `Model\Locator\LocatorInterface::resolveId()` - `$id` parameter
  - `Profiler::start()` and `Profiler::reset()` - `$name` parameter
  - `View\Element\UiComponent\Control\Button\SaveSplitButton::buildOption()` - `$back`, `$class`, `$className`, `$buttonClass`, and `$dropdownButtonAriaLabel` parameters

## [1.4.0] - 2025-08-13

### Added
- **CronExpression Validator**: New comprehensive cron expression validator class with support for:
  - Standard 5-field cron format validation (minute, hour, day, month, weekday)
  - Range validation for all fields with proper min/max values
  - Special character support (*, -, /, ?, comma-separated values)
  - Month and day name aliases (jan, feb, sun, mon, etc.)
  - Step expression validation (*/5, 1-10/2)
  - Range expression validation (1-5, 10-15)
  - Comprehensive error reporting with detailed validation messages
- **CronExpression Unit Tests**: Complete test coverage for the cron expression validator

### Changed
- **Copyright Updates**: Updated copyright information across all framework files to 2025
- **Module Update Notice**: Added standardized module update notice in all PHP class headers
- **Code Modernization**: Refactored `TitleProvider::getPageTitleBlockInstance()` to use null coalescing operator for cleaner code
- **AbstractLocator Improvements**: 
  - Removed unused `$escaper` dependency for better performance
  - Improved class docblocks with clearer descriptions
  - Enhanced `LocatorInterface` documentation for better developer experience

### Improved
- **Documentation**: Enhanced PHPDoc comments throughout the framework for better IDE support and developer experience
- **Code Quality**: Applied consistent coding standards and modern PHP practices across all files
- **Performance**: Optimized dependency injection patterns by removing unused dependencies

### Technical Details
- Updated registration.php and phpunit.xml with proper copyright headers
- Standardized copyright notices across 25+ framework files
- Enhanced validation utilities with robust cron expression support
- Improved locator pattern implementation with cleaner abstractions

## [1.3.0] - 2025-04-18

### Added
- Initial framework release with comprehensive utility classes
- DataObject utilities and copy mechanisms
- Module metadata providers and availability checkers  
- Performance profiling tools with memory monitoring
- DateTime utilities (AbstractDateTime, Week, Year classes)
- String processing helpers and formatters
- Brazilian data validators (CPF/CNPJ) with normalizers
- UI component meta configuration generators
- Brazilian postal code and data formatting utilities

### Technical Implementation
- Full PHP 8.x compatibility with strict type declarations
- PSR-12 compliant codebase with comprehensive docblocks
- Unit test coverage for critical components
- Dependency injection patterns throughout
- Magento 2.3.x and 2.4.x compatibility

### Documentation
- Comprehensive README with installation and usage instructions
- Detailed inline code documentation
- Release notes with technical specifications