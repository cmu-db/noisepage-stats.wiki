## Create Table
### Example
```
CREATE TABLE test_table (
    id SERIAL,
    time TIMESTAMPTZ,
    duration NUMERIC,
    db_version TEXT,
    branch TEXT,
    query_mode TEXT,
    build_id TEXT,
    git_commit_id TEXT,
    benchmark_type TEXT,
    scalefactor NUMERIC,
    terminals NUMERIC,
    weight JSONB, 
    result JSONB
);
```
### Explanation
- index: Auto-generated index. Start from 1.
- time: Start time of the performance testing.
- duration: The number of seconds the test was run for.
- db_version: The version of NoisePage.
- branch: The branch name of the tested pull request.
- query_mode: The query mode when running the run_junit.py. Possible values are extended/simple.
- build_id: The build ID in Jenkins.
- git_commit_id: The commit ID of the pull request.
- benchmark_type: The type of benchmark testing. Possible values are noop/smallbank/tatp.
- scalefactor: The size of the database to load.
- terminals: The number of client threads that will issue requests to the DBMS.
- weight: The weight of transactions. Different benchmark types have different weights. But the sum should be 100.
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
- result: Currently we only have one result needed to be stored. Possible values are throughput.

## Insert data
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