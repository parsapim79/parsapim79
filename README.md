# Market data health monitor

Can a running collector still leave a dashboard with stale prices? This offline Python demo checks the latest timestamp for each of six fictional feeds. It illustrates a problem encountered during HQA research.

## Run from this folder
Python 3.10+ with SQLite support. No package installation or credentials required.

```sh
python monitor.py
python -m unittest -v
```

The sample produces **3 fresh feeds out of 6**. A/ETH has just expired, A/SOL has a future timestamp, and B/SOL is missing. Compare the output with [expected.json](expected.json).

## Design
JSON input → field validation → temporary SQLite table keyed by route → freshness report.
Times use Unix seconds. Age must be nonnegative and strictly below the TTL. The newest timestamp wins even when packets arrive out of order. A future timestamp flags the route for investigation. Equal timestamps preserve the first observation. Invalid prices or unknown routes stop the batch.

To experiment, copy sample.json, change the clock to 1061 and run `python monitor.py copy.json`. All observed feeds will have expired. This is a snapshot check. Measuring historical availability requires tracking valid intervals over time.

## Scope and contribution
The project owner defined the original research and reliability requirements and operated the original prototype locally. ChatGPT generated this standalone teaching example and its tests for the portfolio. It uses invented data and contains no exchange access, order placement or private strategy code.
