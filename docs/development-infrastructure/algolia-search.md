---
title: Algolia Search for Project Websites
description: "Add Algolia DocSearch to a FINOS project Docusaurus website."
---

FINOS project documentation websites are usually built with Docusaurus. Docusaurus supports [Algolia DocSearch](https://docusaurus.io/docs/search), a free search service for public developer documentation.

## Request search through FINOS

FINOS has a central Algolia account for all FINOS project websites. A project maintainer emails [help@finos.org](mailto:help@finos.org) to request search for the project website. FINOS creates an Algolia application and provides the application ID, search-only API key, and index name. The maintainer then configures the Docusaurus site with these values.

## Configure Docusaurus

The [classic preset](https://docusaurus.io/docs/search) includes the Algolia theme, so no extra package is needed. Add an `algolia` block to `themeConfig` in `docusaurus.config.js`:

```js
themeConfig: {
  algolia: {
    appId: 'YOUR_APP_ID',
    apiKey: 'YOUR_SEARCH_API_KEY',
    indexName: 'YOUR_INDEX_NAME',
  },
},
```

The search-only API key can be committed to version control. Never commit an Admin API key.

## Crawling

The DocSearch crawler indexes the site once a week by default. Search does not work until the first crawl completes. To request a configuration change or a manual recrawl, email [help@finos.org](mailto:help@finos.org).

## FINOS examples

These FINOS sites configure Algolia DocSearch:

- [FDC3](https://github.com/finos/FDC3/blob/main/website/docusaurus.config.js)
- [CALM](https://github.com/finos/architecture-as-code/blob/main/docs/docusaurus.config.js)
- [Open Source Readiness](https://github.com/finos/open-source-readiness/blob/main/website/docusaurus.config.js)
- [FINOS Community](https://github.com/finos/community/blob/main/website/docusaurus.config.js)

## Other search options

Docusaurus lists [community-maintained local search plugins](https://docusaurus.io/docs/search). [Morphir](https://github.com/finos/morphir/blob/main/website/docusaurus.config.js) uses local search.

For more on project websites, see [Project Documentation](project-documentation.mdx).
