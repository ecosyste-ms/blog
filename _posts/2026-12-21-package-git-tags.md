---
layout: post
title: "Git tags are moving out of Packages API responses"
date: 2026-12-21
---

We're making a small change to the Packages API that users may want to be aware of.

`Package`s have a `repo_metadata` field, containing some data from the corresponding `Repository` for that `Package`, if available. We're moving the `Package.repo_metadata.tags` field to a new top-level `Package.tags_url` field, and you should update your code to match this change, since we will [remove the embedded array](https://github.com/ecosyste-ms/packages/pull/2102) on **1 January 2027**. If you need a refresher on the Packages API's schemas, see [the corresponding documentation](https://packages.ecosyste.ms/docs/index.html).

You'll find the new tags link on individual `Package`s and on each `Package` in standard list responses. Compact responses are unchanged. If you rely on the embedded tags and need more time to switch, please get in touch at [support@ecosyste.ms](mailto:support@ecosyste.ms).

We're making this change to keep the service fast and reduce response sizes for people using the Packages API. We currently include up to 1,000 Git tags with each package, even when several packages on the same page come from the same repository. In a test with 250 popular npm packages, removing those arrays cut the response from 33.7 MB to 7.5 MB, or from 3.7 MB to 1.0 MB with gzip.

The tags endpoint returns 100 tags per page by default. To fetch all the tags we currently store for React in one request, set `per_page=1000`.

```sh
curl 'https://packages.ecosyste.ms/api/v1/registries/npmjs.org/package_tags/react?per_page=1000'
```

Packages in a monorepo share the same Git tags, but each tag's `related_versions` array only includes releases of the package you requested. For example, the tag `v1.2.3` matches versions `1.2.3` and `v1.2.3`. Each match includes the version number and its `version_url`. If neither version exists for that package, the array is empty.

Use the top-level `Package.tags_url` for tags with matching package versions from the Packages API. If you want to browse repository tags beyond the 1,000 we store, you can get this data from the Repos API using a separate URL found at `Package.repo_metadata.tags_url`.

If you only need the number of tags, you can keep using `repo_metadata.tags_count`. The `related_tag` field on individual package versions will stay the same.
