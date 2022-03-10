# Emergency Runbook -- newrelic.com/instant-observability

## Rolling back a release

Use the Gatsby Cloud UI to select a previous build and redeploy that build.

Steps to redeploy in Gatsby Cloud:

1. Log into Gatsby Cloud with Github two-factor.
2. Select the instant observability site (linked below).
3. Click View production history to see all the previous builds that have run.
4. Find the appropriate build to roll back to. Click Publish to deploy that build of the site.
5. Validate once the deploy is finished.
6. Notify the team and the @hero in #help-deven-websites of the rollback so we can address the underlying issue.

## When to rollback a release

The standout case is if we introduce a change (or changes) that cause problems in the site and alert us.

If there is a transient problem, or a particular functionality or aspect of the site is broken but not triggering an alert or due to a change made, rolling back the site may not resolve the issue.

## Cache related
The site is run behind a fastly account that handles cache cookies for us. If you believe this is an issue with the cache and it needs to be flushed, contact the website team in the #help-website slack channel.

## Links

* [Gatsby Site](https://www.gatsbyjs.com/dashboard/34e708d2-68a1-48ca-b66f-d2604890b061/sites/ad414bb9-acb5-4ee1-940d-c061e344f843/deploys)

* [Troubleshooting Dashboard](https://staging.onenr.io/0X8wokGmLwx)

* [NR Browser application](https://staging.onenr.io/0xVwglAnMRJ)

* [Catalog Synthetic Check](https://staging.onenr.io/0dOQMXvD4jG)

* [Java Details Synthetic Check](https://staging.onenr.io/0x0jlpBPdjW)

* [Instant Observability Alert Conditions](https://staging-one.newrelic.com/nrai/alerts-classic/policies?account=10956800&state=99d467aa-fb12-7137-f307-1e1f2414b5cd)

* [SSR Troubleshooting Dashboard Page](https://staging.onenr.io/0rVRVyWbKwa)

* [SSR / API Request Success Rate Alert Condition](https://staging.onenr.io/0Zyw48W2rw3)
