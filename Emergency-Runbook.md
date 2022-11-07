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

## Redirect related
Go to the Fastly documentation in the links below and follow the instructions for production redirect issues.

## Links

* [Gatsby Site](https://www.gatsbyjs.com/dashboard/34e708d2-68a1-48ca-b66f-d2604890b061/sites/ad414bb9-acb5-4ee1-940d-c061e344f843/deploys)

* [Troubleshooting Dashboard](https://staging.onenr.io/0GbRmbANNjy)

* [NR Browser application](https://staging.onenr.io/0NgR745Y0jo)

* [Catalog Synthetic Check](https://staging.onenr.io/08dQeqGLoQe)

* [Landing page Synthetic Check](https://staging.onenr.io/0Zyw4yB63R3)

* [Critical Alert Policy](https://staging.onenr.io/0z7wk32omwL)

* [Non-critical Alert Policy](https://staging.onenr.io/01Owvbnvlwv)

* [PagerDuty team](https://newrelic.pagerduty.com/teams/P14PZMN/users)

* [Quickstart preview dashboard](https://staging.onenr.io/0a2wdn0LGjE)

* [Fastly Documentation](https://newrelic.atlassian.net/wiki/spaces/GROWTHLIFECYCLE/pages/2617213023/I+O+Fastly+Documentation)
