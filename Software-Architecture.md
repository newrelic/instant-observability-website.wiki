# Instant Observability Software Architecture
This document covers the overall software architecture of this project. This is split into 3 parts, the fetching of new quickstarts, the deployment process (CD), and the production architecture. 
 
### Quickstart Fetch Workflow
This Github workflow runs every 4 hours, grabs the latest quickstarts from nerdgraph (New Relic Graphql), and commits them back to the repository. That commit then triggers a new deployment of the site.
![io_quickstart_fetch](https://user-images.githubusercontent.com/70179303/160671763-e518549c-f73a-4e88-828d-537d8e8f1000.png)

### Continuous Deployment Architecture
This is a small diagram to explain how we handle continuous deployments. This is done by Gatsby Cloud detecting new commits to the repository via their `Gatsby Build Service` bot.
![io_deployment_process](https://user-images.githubusercontent.com/70179303/160671785-db904743-0feb-43b7-b8cf-ff6a5ac36dcc.png)

### Site Architecture
This is an overview of the production deployment of the site. It covers hosting in Gatsby Cloud and the proxy from newrelic.com.
![io_site_arch](https://user-images.githubusercontent.com/70179303/160671804-1b1e9879-28ec-49a9-b00a-e567eaf71899.png)
