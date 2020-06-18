## Create Table
### Syntax
```
CREATE TABLE test (
    index NOT NULL UNIQUE,
    branch TEXT,
    query_mode TEXT,
    build_id TEXT,
    git_commit_id TEXT,
    time TIMESTAMPTZ,
    benchmark_type TEXT,
    result JSONB, # Currently we only have one result needed to be stored.
        # throughput
    weight JSONB, # This is the weight of transactions. Different benchmark type have different weights. But their sum should be 100.
    scalefactor NUMERIC,
    terminals NUMERIC
);
```
### Explanation
- index: Auto-generated index. Start from 1.
- branch: The branch name of the tested pull request.
- query_mode: The query mode when running the run_junit.py. Possible values are extended/simple.
- build_id: The build ID in Jenkins.
- git_commit_id: The commit ID of the pull request.
- time: Start time of the performance testing.
- benchmark_type: The type of benchmark testing. Possible values are noop/smallbank/tatp.
- result: Currently we only have one result needed to be stored. Possible values are throughput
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
- scalefactor: The size of the database to load.
- terminals: The number of client threads that will issue requests to the DBMS.
