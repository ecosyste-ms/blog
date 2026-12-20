---
layout: post
title: "Git tags are moving out of Packages API responses"
date: 2026-12-21
---

If you read `repo_metadata.tags` from the Packages API, please switch to the top-level `tags_url` before **1 January 2027**, when we plan to [remove the embedded array](https://github.com/ecosyste-ms/packages/pull/2102). `repo_metadata` is a copy of the package's repository record, which today includes its Git tags. The same tags are available from the paginated endpoint at `tags_url`, and both fields are described in the [API docs](https://packages.ecosyste.ms/docs/index.html).

You'll find the new tags link on individual packages and on each package in standard list responses. Compact responses are unchanged. If you rely on the embedded tags and need more time to switch, please get in touch at [support@ecosyste.ms](mailto:support@ecosyste.ms).

We're making this change to keep the service fast and reduce response sizes for people using the Packages API. We currently include up to 1,000 Git tags with each package, even when several packages on the same page come from the same repository. In a test with 250 popular npm packages, removing those arrays cut the response from 33.7 MB to 7.5 MB, or from 3.7 MB to 1.0 MB with gzip.

The tags endpoint returns 100 tags per page by default. To fetch all the tags we currently store for React in one request, set `per_page=1000`.

```sh
curl 'https://packages.ecosyste.ms/api/v1/registries/npmjs.org/package_tags/react?per_page=1000'
```

Packages in a monorepo share the same Git tags, but each tag's `related_versions` array only includes releases of the package you requested. For example, the tag `v1.2.3` matches versions `1.2.3` and `v1.2.3`. Each match includes the version number and its `version_url`. If neither version exists for that package, the array is empty.

A package has two `tags_url` fields because `repo_metadata` is copied from the Repos API. The top-level `tags_url` is served by the Packages API from the 1,000 tags we store per repository, with matching package versions added to each tag, while `repo_metadata.tags_url` links to the Repos API and pages through every tag in the repository.

If you only need the number of tags, you can keep using `repo_metadata.tags_count`. The `related_tag` field on individual package versions will stay the same.
