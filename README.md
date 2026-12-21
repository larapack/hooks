> [!NOTE]
> **This project is archived.** 👋
>
> Hooks was built for [Voyager](https://github.com/thedevdojo/voyager), and with Voyager now archived, we're retiring Hooks along with it. The code stays here, read-only, for anyone who wants to look back or fork it.
>
> A big thank you to everyone who used it, reported issues and contributed over the years. 💛

![Hooks](https://raw.githubusercontent.com/larapack/hooks/master/resources/logo.png)

<p align="center">
<a href="https://travis-ci.org/larapack/hooks"><img src="https://travis-ci.org/larapack/hooks.svg?branch=master" alt="Build Status"></a>
<a href="https://styleci.io/repos/76883435/shield?style=flat"><img src="https://styleci.io/repos/76883435/shield?style=flat" alt="Build Status"></a>
<a href="https://packagist.org/packages/larapack/hooks"><img src="https://poser.pugx.org/larapack/hooks/downloads.svg?format=flat" alt="Total Downloads"></a>
<a href="https://packagist.org/packages/larapack/hooks"><img src="https://poser.pugx.org/larapack/hooks/v/stable.svg?format=flat" alt="Latest Stable Version"></a>
<a href="https://packagist.org/packages/larapack/hooks"><img src="https://poser.pugx.org/larapack/hooks/license.svg?format=flat" alt="License"></a>
</p>

Made with ❤️ by [Mark Topper](https://marktopper.com)

# Hooks

Hooks is a extension system for your [Laravel](https://laravel.com) application.

# Installation

Install using composer:

```
composer require larapack/hooks
```

Then add the service provider to the configuration:
```php
'providers' => [
    Larapack\Hooks\HooksServiceProvider::class,
],
```

# Packages

Packages can be found on [larapack.io](https://larapack.io).

# Integrations

- [Voyager Hooks](https://github.com/larapack/voyager-hooks) - Hooks supported directly in the Voyager admin panel.
