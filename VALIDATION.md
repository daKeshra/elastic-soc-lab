# Reproducing the checks

Select the time range explicitly in Discover. Use one host and a time window without rotation. The example hostname below is a placeholder.

## Verify a new marker

On Ubuntu, emit one unique message and copy its exact spelling from the terminal.

```bash
marker="lab-delivery-$(date -u +%Y%m%dT%H%M%SZ)"
printf '%s\n' "$marker"
logger -t lab-validation "$marker"
sudo tail -n 5000 /var/log/syslog | grep -F -- "$marker"
```

Replace the example hostname and marker below. Search from just before generation through collection. Check the marker when the reader has reached its source position and repeat after another refresh.

```esql
FROM lab-logs-filebeat-*
| WHERE host.name == "ubuntu-lab" AND log.file.path == "/var/log/syslog"
| WHERE MATCH_PHRASE(message, "paste-marker-here")
| STATS copies = COUNT(*), last_seen = MAX(@timestamp) BY input.type, log.offset
| LIMIT 20
```

One row with one copy is the expected result. A missing row requires checking local delivery, file rotation and backlog. Keep the same marker for the retest.

## Check for repeated lines

```esql
FROM lab-logs-filebeat-*
| WHERE host.name == "ubuntu-lab" AND log.file.path == "/var/log/syslog" AND log.offset IS NOT NULL
| SORT @timestamp DESC
| LIMIT 5000
| STATS copies = COUNT(*) BY log.file.path, log.offset, message
| STATS pairs = COUNT(*), repeated = COUNT(*) WHERE copies > 1, documents = SUM(copies)
| LIMIT 1
```

Repeat with /var/log/auth.log. A count of zero repeated pairs only describes the returned sample. Check the number of documents before drawing conclusions.

## Check replay without clearing data

Compare recent indexed log.offset values with the current file size and original time prefix. Verify the file identity has stayed the same. A two-minute journal sample is a quick check for debug output.

```bash
sudo stat -c '%i %s' /var/log/syslog
sudo journalctl -u logstash --since '2 minutes ago' --no-pager | grep -c '=>'
```

Record zero matches as a limited observation. Verify journal access and service status separately. Avoid deleting logs or resetting the Filebeat registry during investigation.
