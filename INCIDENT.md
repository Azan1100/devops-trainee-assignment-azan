# Incident Report

## Summary

On March 5, 2026, between 02:13 AM and approximately 02:25 AM, the URL shortener API experienced significant latency and intermittent request failures. Users reported slow responses and timeouts during this period.

The incident was caused by a Redis background save (BGSAVE) operation that generated high disk I/O, significantly increasing Redis command latency and degrading overall API performance.

---

## Impact

- API response times increased from normal (~10 ms) to over 1000 ms.
- Several requests failed with HTTP 504 Gateway Timeout.
- Health checks reported Redis timeouts between 02:19 and 02:21.
- End users experienced slow responses and temporary service disruption.

---

## Timeline

**01:45** – Application started successfully and Redis connection established.

**02:13** – First warnings of elevated response times appear.

**02:14** – Redis command latency exceeds threshold (78 ms).

**02:16** – Redis BGSAVE operation begins, warning about possible degraded performance.

**02:17–02:18** – Redis latency increases significantly (up to 1547 ms). API response times exceed 1 second.

**02:18–02:21** – Multiple API requests fail with HTTP 504 Gateway Timeout. Health checks report Redis timeouts.

**02:21** – Redis BGSAVE completes and disk I/O begins returning to normal.

**02:22–02:24** – System gradually recovers as Redis latency decreases.

**02:25** – API response times return to normal (~10–15 ms) and health checks pass.

---

## Root Cause

The root cause of the incident was a Redis background save (BGSAVE) operation that caused high disk I/O on the server. This increased Redis command latency significantly, which impacted the API because it relies on Redis for storing and retrieving shortened URLs.

The increased latency led to slow API responses and eventually caused request timeouts.

---

## Resolution

The system recovered automatically once the Redis BGSAVE operation completed and disk I/O returned to normal.

---

## Preventive Actions

To prevent similar incidents in the future, the following actions are recommended:

- Schedule Redis persistence operations during low-traffic periods.  

- Monitor Redis latency and disk I/O metrics.  
  Reference: https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/latency/

- Configure Redis with optimized persistence settings.  
  Reference: https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/

- Implement alerting for Redis latency spikes.  
  Reference: https://redis.io/docs/latest/operate/rs/monitoring/observability/

- Consider separating Redis storage onto faster disk or dedicated infrastructure. 

---