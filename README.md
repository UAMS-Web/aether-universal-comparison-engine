# Aether Universal Comparison Engine

A Statamic add-on that gives the site one comparison engine: a single set of operators (equality and identity, relational and range, and set operations) whose outcome is the same whether the subject or the criteria is a single value or an array. It exists so that code which needs a comparison does not define its operators ad hoc. The proposal is `UAMS-Web/aether-universal-comparison-engine#1`.

This repository has just been started from the add-on template and holds no engine code yet; the work is filed as issues.

## Requirements

- PHP 8.4 or later
- Statamic 6.43.2 or later

## Installation

**No version can be installed yet**: there is no release. Once there is one, the package installs with:

```bash
composer require uams-web/aether-universal-comparison-engine
```

Statamic discovers the service provider through `extra.laravel.providers` in `composer.json`, so there is nothing to register by hand. To change the add-on's settings, publish its configuration to the host's `config/` directory:

```bash
php artisan vendor:publish --tag=aether-universal-comparison-engine-config
```

## Development

- [Development guide](docs/DEVELOPMENT.md): the host application the add-on is exercised in, and the commands to run.
- [Submission checklist](docs/SUBMISSION.md): the Packagist and Marketplace steps.
- `composer ci` runs the gate: repository guards, Pint, Rector, Larastan and Pest.
