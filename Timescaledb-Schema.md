# Table for OLTPBench test
## Create Table
### Example
```
CREATE TABLE test_table (
  id SERIAL,
  time TIMESTAMPTZ,
  db_version TEXT,
  query_mode TEXT,
  jenkins_job_id TEXT,
  git_branch TEXT,
  git_commit_id TEXT,
  benchmark_type TEXT,
  scale_factor NUMERIC,
  terminals NUMERIC,
  client_time NUMERIC,
  weights JSONB,
  metrics JSONB,
  incremental_metrics JSONB,
  environment JSONB
);

```
### Explanation
- id: Auto-generated index. Start from 1.
- time: Start time of the performance testing.
- db_version: The version of NoisePage.
- query_mode: The query mode when running the run_junit.py. Possible values are extended/simple.
- jenkins_job_id: The job id of the current job in Jenkins.
- git_branch: The branch name where the nightly job runs.
- git_commit_id: The commit id of the current job.
- benchmark_type: The type of benchmark testing. Possible values are noop/smallbank/tatp.
- scale_factor (NUMERIC): The size of the database to load.
- terminals (NUMERIC): The number of client threads that will issue requests to the DBMS.
- client_time (NUMERIC): How long did this test run. 60/600
- weights (JSONB): The weight of transactions. Different benchmark types have different weights. But the sum should be 100.
- metrics (JSONB): OLTPBench test results.
```    
{
    "avg_lat": 36016,
    "max_lat": 593102,
    "min_lat": 790,
    "lat_25th": 5089,
    "lat_75th": 51873,
    "lat_90th": 73860,
    "lat_95th": 83532,
    "lat_99th": 110760,
    "median_lat": 35740,
    "throughput": 221.94876108201564
}
```
- incremental_metrics: 
```
[
    {
        "time": 0,
        "avg_lat": 68.797,
        "max_lat": 593.102,
        "min_lat": 2.137,
        "lat_25th": 38.299,
        "lat_75th": 75.219,
        "lat_90th": 100.245,
        "lat_95th": 108.581,
        "lat_99th": 591.838,
        "median_lat": 66.79,
        "throughput": 116.8
    },
    {
        "time": 5,
        "avg_lat": 47.919,
        "max_lat": 200.277,
        "min_lat": 1.685,
        "lat_25th": 33.376,
        "lat_75th": 66.865,
        "lat_90th": 83.484,
        "lat_95th": 99.341,
        "lat_99th": 142.321,
        "median_lat": 41.724,
        "throughput": 167
    },
    {
        "time": 10,
        "avg_lat": 43.628,
        "max_lat": 136.22,
        "min_lat": 1.407,
        "lat_25th": 9.839,
        "lat_75th": 67.594,
        "lat_90th": 84.931,
        "lat_95th": 102.832,
        "lat_99th": 133.657,
        "median_lat": 37,
        "throughput": 182.2
    }
]
```
- environment (JSONB): 
```
{
    "OS_version": "Linux-4.15.0-101-generic-x86_64-with-Ubuntu-18.04-bionic"
}
```

## Insert data (To be updated)
### Example
```
INSERT INTO test_oltpbench_result (
    time, db_version, query_mode, jenkins_job_id, git_branch, git_commit_id, benchmark_type, scale_factor, 
    terminals, client_time, weights, metrics, incremental_metrics, environment
) VALUES (
    to_timestamp(1593159735), '9.5', 'extended', '35', 'master', '4ed4617', 'noop', 1.0, 4, 60, '{"NoOp": 100}', 
    '{
        "min_lat": 19, "lat_25th": 24, "median_lat": 25, "avg_lat": 27, "lat_75th": 30, "lat_90th": 35, 
        "lat_95th": 39, "lat_99th": 46, "max_lat": 81673, "throughput": 139062.84685445818
    }', 
    '[
        {"time": 0.0, "throughput": 123428.6, "min_lat": 0.019, "lat_25th": 0.026, "median_lat": 0.03, "avg_lat": 0.031, 
            "lat_75th": 0.036, "lat_90th": 0.04, "lat_95th": 0.043, "lat_99th": 0.049, "max_lat": 9.455}, 
        {"time": 5.0, "throughput": 114732.0, "min_lat": 0.02, "lat_25th": 0.027, "median_lat": 0.033, "avg_lat": 0.034, 
            "lat_75th": 0.038, "lat_90th": 0.042, "lat_95th": 0.045, "lat_99th": 0.051, "max_lat": 68.757}
    ]', 
    '{"OS_version": "Linux-4.15.0-101-generic-x86_64-with-Ubuntu-18.04-bionic"}'
);
```

## Notes.
Different benchmark types have different weights. But the sum should be 100.
- noop
  - (empty)
- smallbank
  - Amalgamate
  - Balance
  - DepositChecking
  - SendPayment
  - TransactSavings
  - WriteCheck
- tatp
  - DeleteCallForwarding
  - GetAccessData
  - GetNewDestination
  - GetSubscriberData
  - InsertCallForwarding
  - UpdateLocation
  - UpdateSubscriberData