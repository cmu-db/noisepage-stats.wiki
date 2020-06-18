## Create Table
### Example
```
CREATE TABLE test (
    index NOT NULL UNIQUE,
    time TIMESTAMPTZ,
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
    time, branch, query_mode, build_id, git_commit_id, benchmark_type, scalefactor, terminals, weight, result
) VALUES (
    'to_timestamp(123456789), 'master', 'extended', '35', '4ed4617', 'smallbank', 1.0, 4, 
    '{"Amalgamate": 15, "Balance": 15, "DepositChecking": 15, "SendPayment": 25, "TransactSavings": 15, "WriteCheck": 15}',
    '{"throughput": "20.36"}'
);
```