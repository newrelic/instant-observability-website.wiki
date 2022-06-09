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

* [Troubleshooting Dashboard](https://staging.onenr.io/0z7wkkJ4nwL)

* [NR Browser application](https://staging.onenr.io/0mMRNped8Qn)

* [Catalog Synthetic Check](https://staging.onenr.io/0gbRKXr3ljE)

* [Java Details Synthetic Check](https://staging.onenr.io/0mMRNXYM5Qn)

* [Instant Observability Alert Conditions](https://staging.onenr.io/0eqwy8orpQn)

* [PagerDuty team](https://newrelic.pagerduty.com/teams/PISVADW/users)

* [Quickstart preview dashboard](https://staging.onenr.io/0a7j96JyMQO)

* [Non-critical alert policy](https://staging-one.newrelic.com/nrai/alerts-classic/policies?account=11554270&state=af793661-2d42-24b0-5913-97a5a329b451)
* [Critical alert policy](https://staging-one.newrelic.com/nrai/alerts-classic/policies?account=11554270&state=5e0306a6-8cdc-bbb3-da01-81aaf0eb7459)
