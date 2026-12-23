---
slug: performance-measure-with-many-requests
title: "Performance conclusion drawn from a single request"
type: guide
status: released
wordpress: {}
source: "https://make.wordpress.org/performance/handbook/measuring-performance/best-practices-for-performance-measurement/"
summary: "A single request is noise, so compare medians of many requests on the same site setup before and after a change."
aliases: ["benchmark", "measure performance", "Median", "repeat measurement", "measure TTFB", "profiling vs benchmarking", "comparison measurement"]
updated: 2026-12-20
---

## Why

A page can answer slower after a change that is known to help, because the server, the network or the machine was busy during that one request. A claim like "this made the site faster" needs several requests per variant, and a median instead of one number. Differences in setup are just as misleading: another plugin set, another cache state, debug mode on or different content produce changes that have nothing to do with the code under test.

The WordPress performance team asks for the same site setup in both runs, with unneeded plugins and debug mode off, local sites where possible to remove network noise, and enough requests to get a stable median. Profiling answers where time goes inside one request; benchmarking answers whether a change moved the median. They are different tools and do not replace each other.

## Right

```bash
# Same URL, same state, many samples; line 15 of 30 is an approximate median.
for i in $(seq 1 30); do
  curl -s -o /dev/null -w '%{time_starttransfer}\n' https://example.test/
done | LC_ALL=C sort -n | sed -n '15p'
```

## Test

Run the loop on the unchanged code and again after the change, with the cache warmed the same way each time. Treat a difference as real only when it is larger than the spread between repeated runs of the unchanged code.

## Applies to

Any claim about speed in a pull request, plugin release or hosting change. Field data and lab data answer different questions, so say which one a number comes from.
