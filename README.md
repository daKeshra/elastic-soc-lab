# Investigating duplicate log delivery in an Elastic SOC lab

**Damilare Keshinro** · Independent security monitoring project

Three authentication failures appeared together in Kibana. The original messages placed them five days apart. I investigated how collection delays, overlapping readers and Logstash debug output could distort a security analyst's view of activity.

[Investigation](CASE-STUDY.md) · [Detection queries](rules/README.md) · [Dashboard import](dashboard.ndjson) · [Validation procedure](VALIDATION.md)

## Architecture

```mermaid
flowchart LR
  subgraph U["Ubuntu Server VM"]
    A["Authentication and system logs"] --> F["Filebeat"]
    B["Apache, audit and application files"] --> F
    F -->|loopback TCP 5044| L["Logstash"]
  end
  subgraph W["Windows host"]
    P["Packetbeat"] -->|HTTPS| E["Elasticsearch"]
    K["Kibana"] -->|search| E
    V["Local browser"] -->|loopback 5601| K
  end
  L -->|host-only HTTPS 9200| E
```

VirtualBox NAT provides outbound access. A second adapter carries lab traffic. Windows restricts the lab firewall rule to the Ubuntu address. Filebeat and Logstash communicate on Ubuntu loopback without TLS. The diagram shows configured sources. I validated delivery from syslog and auth.log separately from Windows network telemetry.

## What changed

| Check | Before | After the configuration change |
|---|---|---|
| Authentication collection | 1,342 documents for 393 source lines | 76 distinct lines in 76 documents |
| Syslog collection | One marker appeared through two inputs | No duplicate pairs in a 5,000-record sample |
| Debug output | Logstash printed processed events to stdout | Zero matching debug separators in a two-minute journal sample |

The windows differ. These measurements establish sample quality, not a percentage improvement in throughput. Historical replay was still in progress at the last check.

## Try the dashboard

Use a separate Kibana space with suitable read access. The portable bundle contains two data views, ten visualizations and one dashboard. The live lab used Elastic 9.x. The portable copy has new object IDs and an example hostname. It contains no captured messages or credentials.

1. In a copy of [dashboard.ndjson](dashboard.ndjson), replace `ubuntu-lab` with your VM's exact host name. Use a simple DNS hostname. Confirm the index patterns `lab-logs-filebeat-*` and `packetbeat-*` match your sources.
2. Import through Stack Management → Saved Objects. Review any conflicts before proceeding. Select a time window with data and compare the authentication total against Discover.
3. Ubuntu panels expect `input.type.keyword: log` and `log.file.path.keyword: /var/log/auth.log`. Adapt those fields if your mapping already uses keyword fields or your module uses a different input. Windows panels use Packetbeat documents with `host.os.type: windows`.
4. Run the [queries](rules/README.md) manually. Review original event times before opening an incident.

The dashboard tracks authentication activity, failure messages, sudo commands, accepted SSH messages, events to investigate, network volume, destination ports and addresses. The two timelines use indexed timestamps. Counts of network documents include flow updates.

## Limits and next steps

The lab needs a dedicated least-privilege Logstash publisher, verified source-time parsing and a retention policy before unattended operation. The local Elasticsearch allocation disk thresholds were disabled during this investigation. Review disk headroom and restore protections before extending retention. The portable dashboard was structurally validated. The original dashboard was rendered in Kibana.
