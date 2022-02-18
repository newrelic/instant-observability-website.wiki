# Quickstart Install Flow

## Visual

![Quickstart Install Flow](./images/quickstart_install_diagram.png)

## Explanation

When a user clicks the `Install Quickstart` button, they can be navigated to either the signup page, or the in-product quickstart install page.

The url associated with the button click changes depending on whether or not we think the user is a returning user of New Relic, or a new user. The current implementation for this is a simple cookie check, which is a guess by us as to whether or not someone has interacted with the site previously. I say it is a guess because it is NOT possible to always know whether someone visiting the site is actually a user of New Relic.
