# tamu_seo

A Drupal module for [Archipelago Commons](https://github.com/esmero/archipelago-commons) that keeps
page-level child objects out of search engines.

A multi-page item (a yearbook, a football program, a Primeros Libros volume) is one parent object
plus one child object per page. Each child has a nearly empty page titled "Page N of …". To Google
those are hundreds of thin, near-duplicate URLs that compete with the parent and use up crawl budget.

For every object whose JSON `type` is `Page` or `Leaf` (the same types `/search` leaves out), this
module:

- adds `<meta name="robots" content="noindex, follow">` to the object's page. Search engines drop the
  page but still follow its links, so the parent is still reached;
- leaves the object out of the Simple XML Sitemap.

Parent objects are not changed, and the pages stay findable in the site's own Solr search.

Every page also gets a `<meta name="description">` (WCAG 1.3.1 / SEO scan finding "description
missing"). An object's page uses the object's own JSON `description`, with markup stripped and the text
cut to 160 characters at a word boundary. Every other page, and any object without a description, uses
`TAMU_SEO_DEFAULT_DESCRIPTION`.

The canonical link is left pointing at the page itself. Pointing it at the parent while also saying
`noindex` gives search engines two signals that contradict each other.

## Requirements

- Drupal 10.3 or 11
- Archipelago Commons 1.6.x (`strawberryfield`)
- [Simple XML Sitemap](https://www.drupal.org/project/simple_sitemap) **4.2.3 or later** for the
  sitemap part (the first release with `hook_simple_sitemap_entity_process()`). Without the module,
  only the `noindex` part runs.

## Installation

Copy the `tamu_seo` directory into `web/modules/custom/`, then enable it and rebuild the sitemap:

```bash
drush en tamu_seo -y
drush cr
drush simple-sitemap:rebuild-queue
drush simple-sitemap:generate
```

`drush cr` matters: pages already in the page cache keep their old `<head>` until it is cleared.

## Checking it

```bash
# A page-level object: expect the robots tag
curl -s https://example.org/do/<page-uuid> | grep -i 'name="robots"'

# Its parent: expect nothing
curl -s https://example.org/do/<parent-uuid> | grep -i 'name="robots"'

# Any page: expect exactly one description tag
curl -s https://example.org/ | grep -ic 'name="description"'
```

After deploying, Google Search Console's "Excluded by 'noindex' tag" count should rise over the next
weeks while the indexed count of "Page N of …" URLs falls.

## Later

Collections whose pages carry their own OCR text (newspapers, yearbooks) could be worth indexing page
by page once that text is rendered. Changing `TAMU_SEO_PAGE_LEVEL_TYPES`, or adding an exception there,
is the place to start.
