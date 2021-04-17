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

_changelog.md sits in the root of the Vassar parent theme. It contains a description of every change that has been made to the Vassar parent theme. Just as importantly, it contains the version number for the latest version.

In theory, you should be able to upgrade a site's parent theme simply by swapping in the latest version; no further changes to a site should be required. I've designed the parent theme with the idea that major site-breaking changes are as rare as possible.

 That said, the changelog is what stands between you and the potential disaster that can occur if you upgrade a very old site where the child theme relies on parent theme functionalities that have changed in the latest one. That should be rare—any site-breaking changes would warrant a full version number change, as described above—but still, the changelog will give you the quickest, most thorough impression of what you're about to change when you upgrade a site's parent theme. Trust me, scanning _changelog.md is *far* more convenient than wading through commit descriptions in GitHub.

When making any changes to the parent theme, *always* update _changelog.md. Use the following format:

```
Mar 11, 2021 - v-1.4
====================

## functions.php
* Added a function to get the root parent of a page, so I can add its slug as a class in the HTML tag. This means that if you wanted to apply specific styling to any section's child page, no matter how far down it is, you can do that.
* (Mar 24) In the FAQ formatting section, I now have it check to see not only if a page has FAQ in its title, but also if the `has-index` meta field has been applied to the page. There are two ways to generate TOCs now; the original way, which auto-generated them for FAQs pages, and a more general-purpose way implemented in the PageTOC plugin I wrote later. PageTOC allows one to add a TOC to any page via the `has-index` meta field, regardless of whether it's an FAQ page or not. The issue is that if I removed the first way, there are a lot of FAQ pages without `has-index` that would lose their TOCs; we'd have to go back through and add them back. So I left both methods in place. However, Beth had a page that had both the "FAQ" in its title and the `has-index` meta field, and the scripts were conflicting, generating two different TOCs. So I now have the first method check to see if a page already has a TOC specified before generating one.
```




