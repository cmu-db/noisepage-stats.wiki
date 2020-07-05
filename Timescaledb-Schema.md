# Table for OLTPBench test
## Create Table
### Example
```
CREATE TABLE test_table (
    id SERIAL,
    time TIMESTAMPTZ,
    jenkins_pipeline TEXT,
    jenkins_job_id TEXT,
    git_branch TEXT,
    git_commit_id TEXT,
    git_url TEXT,
    jenkins_url TEXT,
    testing_info JSONB,
    testing_parameter JSONB,
    testing_result JSONB,
    environment JSONB
);

```
### Explanation
- id: Auto-generated index. Start from 1.
- time: Start time of the performance testing.
- jenkins_pipeline: The pipeline name of the current job in Jenkins.
- jenkins_job_id: The job id of the current job in Jenkins.
- git_branch: The branch name of the current job. If the job is triggered by a PR, the git_branch will similar to "PR-1006".
- git_commit_id: The commit id of the current job.
- git_url: The URL of the commit. It can be calculated by git_branch and git_commit_id. The reason why we store it again is that the URLs of jobs triggered by PR and the URLs of jobs triggered by commit are different, and it is hard for Grafana to do this kind of logic.
- jenkins_url: The URL of the Jenkins job. The reason why we store it here is that the URLs of jobs triggered by PR and the URLs of jobs triggered by commits to master have different formats, and it is hard for Grafana to do this kind of logic.
- testing_info: This includes basic info of this test.
  - name: oltpbench
  - type: tpcc
- testing_parameter: This includes all the parameters used for running the test.
  - terminal: 4
  - scale_factor: 0.1
  - query_mode: "extended"
  - client_time: 60
  - weight: 
    - Balance: 12
    - Amalgamate: 10
- testing_result: This includes all the results of this test. The key is throughput/memory_usage, value is another JSONB whose key is either average or progress. When the key is progress, the value is a JSON array which will store time and corresponding throughput.
  - throughput: 
    - average: 65
    - progress: [{"time": 5, "throughput": 25}, {"time": 10, "throughput": 30}]
  - memory_usage:
    - average: 65
    - progress: [{"time": 5, "memory_usage": "32M"}, {"time": 10, "memory_usage": "32M"}]
- environment: This includes the environment details of the testing machine. For now, we plan to hard code all those information.
  - CPU
    - Number of processors: 3
    - model_name: "Intel(R) Xeon(R) CPU E3-1220 v3 @ 3.10GHz"
  - OS version: "18.04.4 LTS (Bionic Beaver)"


## Insert data (To be updated)
### Example
```
INSERT INTO test (
    time, duration, db_version, branch, query_mode, build_id, git_commit_id, benchmark_type, scalefactor, terminals, weight, result
) VALUES (
    'to_timestamp(123456789), 200, '9.5', 'master', 'extended', '35', '4ed4617', 'smallbank', 1.0, 4, 
    '{"Amalgamate": 15, "Balance": 15, "DepositChecking": 15, "SendPayment": 25, "TransactSavings": 15, "WriteCheck": 15}',
    '{"throughput": "20.36"}'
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