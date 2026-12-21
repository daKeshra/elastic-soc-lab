# Detection queries

Run each ES|QL file in Kibana Discover against the lab data. These are tested manual searches. No rule scheduler, notification connector or automated response is enabled.

| Query | Starting threshold | Validation on 21 December 2026 |
|---|---|---|
| [Authentication failures](auth-failures.esql) | At least three matching messages per host in a fixed five-minute bucket | One bucket with three older messages in the day view |
| [Reader overlap](reader-overlap.esql) | More than one input type for a matching auth line | 393 shared lines represented by 1,342 documents in the day view |
| [Logstash replay](logstash-replay.esql) | At least 1,000 Logstash-prefixed lines per host per five minutes | Four buckets in a 15-minute search, including partial boundary buckets |

## Triage

**Authentication.** Check message time, PAM service, account and source before classifying. Multiple lines can describe one attempt. Fixed buckets can split a burst. The lab selects the log reader while historical duplicate data remains.

**Reader overlap.** Compare file identities and rotation dates. A restarted consumer can replay a record through the same reader type, which this query alone cannot detect. Use the duplicate check in [validation](../VALIDATION.md) as a second test.

**Logstash replay.** Compare current journal output with message prefixes and file offsets. A high count can reflect old data, debugging or a genuine service problem. Verify progress before restarting anything. Use a short time range on constrained hosts. Thresholds are lab starting points and require tuning for other workloads.
