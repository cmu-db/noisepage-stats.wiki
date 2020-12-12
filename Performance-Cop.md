# Overview
The performance cop is designed to prevent negative performance impacts from unknowingly being merged into the master branch. When a developer submits a PR the CI pipeline is run. During the CI pipeline, several performance tests are run. When the CI pipeline finishes the performance cop compares the performance test results against tests with the same parameters that were most recently run against the master branch. The performance cop will generate a status for the PR based on the comparison of the results. 

# Technologies
- Performance Storage Service
    - Django
    - Github API
- [NoisePage Performance Cop Github App](https://github.com/settings/apps/noisepage-performance-cop)
- Time-Series Database
    - TimescaleDB

# Runtime View
[![](https://github.com/cmu-db/noisepage-stats/blob/master/docs/performance_cop_allocation_view.png)](https://github.com/cmu-db/noisepage-stats/blob/master/docs/performance_cop_allocation_view.png)

When a developer creates a PR it generates an event that the NoisePage Performance Cop Github app is subscribed to. When the create event occurs it is sent to the performance storage service which initializes a [Github check run](https://docs.github.com/en/free-pro-team@latest/rest/guides/getting-started-with-the-checks-api) for the PR. When the CI pipeline completes this creates a [Github status](https://docs.github.com/en/free-pro-team@latest/rest/reference/repos#statuses). This status creation generates an event that the NoisePage Performance Cop Github app is subscribed to. This event is sent to the performance storage service which will then query the time-series database for the most recent performance results associated with that PR branch. The performance storage service then extracts the test configuration from each of the performance results and queries the time-series database for the most recent performance results from the master branch with those test configurations. The performance storage service then compares the percentage difference between the two results. Finally, the performance storage service updates the check run as completed and assigns a status based on the worst performance difference as follows:

| Min % Change  | Status  |
| ------------- | ------- |
| >= (0%)       | Success |
| (0%) to (-5%) | Neutral |
| < 5%          | Failure |

The check run additionally displays all the information for each performance test in its details.

# Module View
The following is a chart show the code dependencies in the performance storage service, relating to the OLTPBench tests.

[![](https://github.com/cmu-db/noisepage-stats/blob/master/docs/performance_cop_module_view.png)](https://github.com/cmu-db/noisepage-stats/blob/master/docs/performance_cop_module_view.png)
