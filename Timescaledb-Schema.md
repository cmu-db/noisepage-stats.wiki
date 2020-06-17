Create Table
```
CREATE TABLE test (
    index NOT NULL UNIQUE,
    branch TEXT,
    query_mode TEXT,
    build_id TEXT,
    git_commit_id TEXT,
    time TIMESTAMPTZ,
    benchmark_type TEXT,
    result JSONB,
        # We only have throughput now.
    weight JSONB,
    scalefactor NUMERIC,
    terminals NUMERIC
);
```