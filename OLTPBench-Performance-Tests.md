# Overview
The OLTPBench tests are designed to test the performance of the system. The test results are stored so that the performance can be tracked over time. The purpose is to add visibility to performance trends in order to prevent the degradation of performance over time. 

# Technologies
- [OLTPBench Script](https://github.com/cmu-db/noisepage/tree/master/script/testing/oltpbench)
    - Python
    - [OLTPBench](https://github.com/oltpbenchmark/oltpbench)
- Performance Storage Service
    - Django
- Time-Series Database
    - TimescaleDB
- Data Visualization
    - Grafana

# Runtime View
[![](https://github.com/cmu-db/noisepage-stats/blob/master/docs/oltpbench_allocation_view.png)](https://github.com/cmu-db/noisepage-stats/blob/master/docs/oltpbench_allocation_view.png)

The Jenkins pipeline executes the OLTPBench python script which runs a number of OLTPBench tests and the result of each test is sent to the performance storage service via a RESTful API call. The performance storage service validates the payload, converts it into a format suitable for storage, and stores it in the time-series database. Grafana queries the database in order to display visualizations of the results.

# Module View
The following is a chart show the code dependencies in the performance storage service, relating to the OLTPBench tests.

[![](https://github.com/cmu-db/noisepage-stats/blob/master/docs/oltpbench_module_view.png)](https://github.com/cmu-db/noisepage-stats/blob/master/docs/oltpbench_module_view.png)

# Schema
See the [Timescaledb Schema](https://github.com/cmu-db/noisepage-stats/wiki/Timescaledb-Schema#oltpbench_results-table) wiki for details about the schema.