# The five-minute authentication spike that spanned five days

**21 December 2026 · Lab incident review · Damilare Keshinro**

## Decision

I classified the apparent spike as a collection-time artifact. The evidence did not establish a coordinated authentication attack. I kept the original records and separated the collection fault from the security question.

## Evidence and reasoning

1. **Check delivery.** Filebeat reached Logstash on Ubuntu loopback. Logstash still retried the previous Windows address while shutting down. I moved the Elasticsearch output to the host-only address. A temporary, process-specific redirect let the old process reconnect. After restart the temporary routing changes were removed and Windows observed established connections.
2. **Check visibility.** The original data view excluded the daily indices created by Logstash. I corrected it and used Discover to separate log files, hosts and reader types. An empty dashboard had been ambiguous.
3. **Prove duplication.** A single test line appeared twice at byte offset 81,294,543. The filestream copy arrived at 14:10:51 and the log copy at 14:36:41 WAT. I grouped authentication records by host, file, offset and message. Each of 393 groups appeared through both readers. The log input delivered 393 documents and filestream delivered 949. Of the filestream groups, 278 repeated. Rotation can reuse offsets, so I paired them with message content.
4. **Investigate volume.** All 200 sampled syslog prefixes contained Logstash. The pipeline printed debug representations of events to stdout while Filebeat read system logs. That pattern supports a feedback-loop hypothesis. A separate sample of 100 contained 54 debug separators in the first 65 characters.
5. **Test the alert.** The authentication query grouped three messages at 13:50 WAT on December 21. Original log prefixes showed October 22 at 14:50:21 and October 27 at 13:17:41 and 13:17:44. One mentioned sudo. None mentioned sshd. I could not infer a common actor or an SSH attack from those records.

## Remediation and retest

I removed the rubydebug stdout output, kept Elasticsearch output enabled, and assigned syslog and authentication collection to the system module. Apache collection remained with the Apache module. The custom input retained audit and application paths. I left the registry and historical indices intact.

After restart, a 15-minute dashboard sample contained 162,125 syslog and 76 authentication documents. The sampled 5,000 syslog lines and all 76 authentication lines each had one copy per offset and message pair. The SOC view counted 465 authentication records over four hours, consistent with an earlier 389 plus 76.

The journal check found zero debug separators in two minutes. At 16:15 WAT the highest recently indexed offset was approximately 563 MB against a 4.71 GB file. At 16:15–16:20 the replay detector still counted 857,576 Logstash-prefixed lines. These measures can coexist when old output remains on disk. The post-change marker was typed with a spelling variation. Neither spelling appeared in the 15-minute check. End-to-end latency and single delivery of a fresh marker remain open.

## What I would change before escalation

Preserve source time, collection time and ingestion time separately. Verify timezone and year handling for yearless syslog entries. Group authentication signals by account and source where parsed fields exist. Compare the original messages and rotation history before deduplicating. Keep pipeline health alerts separate from security investigations.
