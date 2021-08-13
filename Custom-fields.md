The following are custom fields that

## `has-index`
When set to `true`, this adds a hierarchical table of contents to the top of a page, based on the headings in the content.

### Notes

- If a heading contains an ampersand, it won't appear in the index.
- The heading hierarchy must be correct: `h2`s followed by `h3`s, etc. A gap in the hierarchy—an `h2` followed by an `h4`—might cause the index to not appear.

## `vpress__no-subnav`
When set to `true`, this hides sidenav on a page that would otherwise automatically have it. You might use this for a page that has subpages but no content itself; hide the sidenav and put those links in the main content area of that page. (There are a lot of pages like this on Offices.)