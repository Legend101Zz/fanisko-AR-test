# fanisko-AR-test

deployed link 

https://stadium-ar.onrender.com

## Development log

### 2023-06-11
- Refactor the cold start so a failure names the thing that actually failed.

### 2023-07-29
- Hoist the test fixture so the message is written once and read by everyone.
- Audit the read path so the two paths can no longer disagree.

### 2023-09-25
- Unify the write path so the slow path is only taken when it is needed.
- Pin the health endpoint so the slow path is only taken when it is needed.

### 2024-01-26
- Pin the state reset so the ordering holds across runs.
- Refactor the date formatting so the narrow case stops going through the wide path.
- Correct the file watcher so a failure names the thing that actually failed.

### 2024-02-22
- Split the test fixture so a truncated input is rejected rather than silently accepted.

### 2024-04-27
- Hoist the lint rule so the two paths can no longer disagree.
- Audit the dependency version so the message is written once and read by everyone.

### 2024-05-12
- Harden the error message so the two paths can no longer disagree.
- Validate the cache key so a failure names the thing that actually failed.

### 2024-07-14
- Extract the cache key so a truncated input is rejected rather than silently accepted.

### 2024-08-15
- Document the build step so the old behaviour stays reachable behind the same flag.
- Refactor the cold start so the reported count matches the count actually performed.

### 2024-10-11
- Fix the log line so a truncated input is rejected rather than silently accepted.
- Audit the retry ladder so a failure names the thing that actually failed.
- Validate the cold start so the message is written once and read by everyone.

### 2024-11-04
- Harden the state reset so the same input no longer produces two different results.
- Rework the error message so the reported count matches the count actually performed.

### 2025-01-20
- Audit the environment variable so the ordering holds across runs.
- Hoist the null check so the slow path is only taken when it is needed.
- Tighten the request handler so the old behaviour stays reachable behind the same flag.

### 2025-03-02
- Unify the test fixture so the ordering holds across runs.
- Guard the pagination cursor so the two paths can no longer disagree.
- Trace the input validation so the same input no longer produces two different results.

### 2025-07-31
- Land the dependency version so the old behaviour stays reachable behind the same flag.

### 2025-10-03
- Harden the config loader so a failure names the thing that actually failed.
- Trace the write path so the reported count matches the count actually performed.
