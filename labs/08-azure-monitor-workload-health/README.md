# Azure Monitor Workload Health, Alerts, and Workbooks

## Objective
Use Azure Monitor and Application Insights to examine availability, errors, latency, and resource utilisation; configure alerting; and build an operational workbook.

## Environment / Resources
- Temporary Pluralsight Microsoft Azure sandbox
- Azure Monitor and Application Insights
- Kusto Query Language (KQL)
- Alert rule and Action Group
- Azure Workbook
- VM metrics

## Architecture
**Workload activity -> telemetry -> Azure Monitor/Application Insights -> KQL and metrics -> Workbook/Alert**.

## Configuration
I reviewed availability, failures, response latency and VM CPU, queried `availabilityResults`, configured operational alerting, and created workbook views.

## What I Did
A key KQL query was:

```text
availabilityResults
| where timestamp > ago(30m)
| project timestamp, name, location, success, duration, message
| order by timestamp desc
```

The results showed:
- healthy endpoint: successful and roughly 144-167 ms
- slow endpoint: successful but roughly 2.6-2.7 seconds
- controlled-failure endpoint: unsuccessful with HTTP 500 responses

## Verification / Evidence
KQL availability telemetry:

![KQL availability health signals](images/kql-availability-health-signals.png)

Availability-duration workbook view:

![Availability duration](images/workbook-availability-duration.png)

VM CPU workbook view:

![VM CPU percentage](images/workbook-vm-cpu.png)

An alert rule and Action Group notification destination were configured. The notification email address was verified, but an alert transitioning into a fired state was not independently captured, so this portfolio does not claim observed alert firing.

## What I Learned
Metrics provide numerical measurements over time; logs provide richer event records for investigation. A workload can be available yet degraded, as shown by successful requests with much higher latency. KQL pipes pass the result of one stage into the next filter or transformation.

## Security / Operational Considerations
Alerts should target meaningful operational conditions and severity should reflect impact. Action Group contact information should not be exposed in public evidence. Workbooks complement alerts: alerts notify, while workbooks support investigation and comparison.

## Cleanup
Monitoring resources and telemetry expired with the temporary sandbox.
