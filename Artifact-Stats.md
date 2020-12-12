# Overview
The artifact stats metrics are a collection of sanity check metrics. They include things like binary size, memory usage on start, and compile time. These will give insight into whether something is off with the system. Eventually, these metrics will also be useful to compare NoisePage with other DBMSs.

# Technologies
- [Artifact Stats Script](https://github.com/cmu-db/noisepage/tree/master/script/testing/artifact_stats)
    - Python
- Performance Storage Service
    - Django
- Time-Series Database
    - TimescaleDB
- Data Visualization
    - Grafana

# Runtime View
[![](https://github.com/cmu-db/noisepage-stats/blob/master/docs/artifact_stats_allocation_view.png)](https://github.com/cmu-db/noisepage-stats/blob/master/docs/artifact_stats_allocation_view.png)

The Jenkins pipeline executes the artifact stats python script which runs a "collectors". The collectors measure the different artifact metrics and all these metrics are bundled together. The bundle of metrics is sent to the performance storage service via a RESTful API call. The performance storage service validates the payload, converts it into a format suitable for storage, and stores it in the time-series database. Grafana queries the database in order to display visualizations of the results.

# Module View
The following is a chart show the code dependencies in the performance storage service, relating to the artifact stats.
[![](https://github.com/cmu-db/noisepage-stats/blob/master/docs/artifact_stats_module_view.png)](https://github.com/cmu-db/noisepage-stats/blob/master/docs/artifact_stats_module_view.png)

# Schema
See the [Timescaledb Schema](https://github.com/cmu-db/noisepage-stats/wiki/Timescaledb-Schema#artifact_stats_results-table) wiki for details about the schema.
# Design Decisions
## Modifiability
