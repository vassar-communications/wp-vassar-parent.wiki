# Versioning and changelogging

This is really important.

## Versioning

I'm using the [SemVer](https://semver.org/) versioning system. The format for this is major.minor.patch.

Basically:

* If you make major changes that are likely to break something, like changing template markup, renaming a function, or radically restructuring something, increase the major version number (1.X to 2.0)
* If you make a minor change, like adding a feature or making a markup change that isn't going to break existing sites, increase the minor version number (1.1 to 1.2)
* If you make a patch change, like a bugfix that isn't going to break existing sites, increase the patch version number (1.0 to 1.0.1).

In my experience, most changes are minor or patches.

## The changelog

_changelog.md sits in the root of the Vassar parent theme. It contains a description of every change that has been made to the Vassar Parent Theme (VPT). Just as importantly, it contains the version number for the latest version.

In theory, you should be able to upgrade a site's parent theme simply by swapping in the latest version; no further changes to a site should be required. I've designed the parent theme with the intention that major site-breaking changes should be as rare as possible.

That said, the changelog is what stands between you and the potential disaster that can occur if you upgrade a very old site where the child theme relies on parent theme functionalities that have changed. Comparing the site's changelog to the current VPT changelog will give you the quickest, most thorough impression of what you're about to change when you upgrade a site's parent theme. Trust me, scanning _changelog.md is *far* more convenient than wading through commit descriptions in GitHub.

When making any changes to the parent theme, *always* update _changelog.md. Use the following format:

```
[Month] [Day], [Year] - v-[version]
===================================

## file_that_changed.php
* [[ description of changes ]]
* [[ description of changes ]]

```




