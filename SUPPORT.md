# Support

The packages here are made and kept by one maintainer, in the open, without a paid plan. This is what you can
count on.

## Asking and reporting

- **A bug, or a question**: an issue in the repository of the package concerned, with the versions (`composer show
  eugene-erg/*`), PHP, and the smallest input that shows it.
- **A vulnerability**: not an issue — see the [security policy](SECURITY.md).
- Answers come as time allows: there is no response time guaranteed. A bug with a failing test, or a pull request
  that fixes it with one, is looked at first.

## Versions

Releases follow [Semantic Versioning](https://semver.org):

- **Patch** (x.y.**Z**): fixes only. Upgrade without reading anything.
- **Minor** (x.**Y**.0): new features, nothing removed or changed in what is public. A part to be removed is marked
  `@deprecated` first, with what replaces it, in a minor release before the major that removes it.
- **Major** (**X**.0.0): changes of what is public. Changes that break are collected and released together, not one
  major for each; the readme of the package says how to upgrade (an "Upgrading to X" section).

What is public: the classes, interfaces, methods and constants not marked `@internal`, configuration keys, command
names and options, and the files a package writes. Classes marked `@internal`, the layout of the tables (changed
only by the package's own migrations), and the text of exception messages are not.

## Which versions get fixes

| | Bug fixes | Security fixes |
|---|---|---|
| The current major (its latest minor) | ✅ | ✅ |
| The previous major | — | for 6 months after the next major is released |
| An LTS major | until the next major, as any | for **2 years** from its release, whatever comes after it |
| Older | — | — |

- **Every major lives at least 12 months**: it gets security fixes for 12 months from its release at the least,
  even if the next major comes sooner.
- **A new major comes no sooner than 6 months after the previous one** of the same package: changes that break are
  collected and wait for it.
- **LTS (long-term support)**: once a year, the current major of a package is declared LTS — in its readme and in
  the notes of its release — for whoever needs to stay on one version. The first LTS of every package is its major
  current at the end of December 2026.

The packages of the ICU i18n translator took one more major in December 2026, sooner than the 6 months, to change
what is public before others depend on it: `icu-i18n-translator` 5 and the packages released for it. These majors are
their first LTS; the ones before get security fixes for the 12 months.

The 12 months and the LTS hold for the majors current when this policy was published and those after them; a major
already followed by another then keeps the 6 months of a previous major. The readme of every package lists its
supported versions with their dates.

A fix is released as a patch of the latest minor of a supported major.

## PHP and frameworks

- A package supports the PHP versions in its `composer.json`, every one checked in CI.
- Support for a PHP version, or a framework version, is dropped only in a major release, and not before the PHP
  version (or the framework version) stops getting security fixes itself.

## Quality

Every package is checked in CI on each PHP version it supports: PHPStan at its strictest level (with the strict and
deprecation rules), Laravel Pint, and its tests, with line coverage kept at 100%.
