# Alarm probable-cause mapping review

The [review manifests](probable-cause-mapping-review.yaml) propose two
ConfigMaps that jointly provide the authoritative probable-cause configuration:
one cause registry and one alert-name mapping. They replace the embedded
candidate and optional ConfigMap extension. The current services do not load
this pair yet.

The [CSV evidence ledger](probable-cause-mapping-review.csv) records each
observed `(alertName, severity)` pair, its rule expression, and the rationale
for the proposed cause. It is review evidence, not a runtime mapping input.

## Coverage and review status

The 2026-11-30 collector-input snapshot contains **500 rule rows, 290 distinct
alert/severity pairs, and 268 alert names**. No alert name was assigned
different cause codes across its observed severities, so the mapping ConfigMap
has one code per alert name. The registry has **17 cause codes**, including
`"0"`.

Across the 290 observed pairs, the CSV's `mappingAssessment` column marks
**108** as `direct`, **31** as `provisional`, and **151** as `indeterminate`.
The 31 provisional pairs cover 29 alert names. Their rationales flag assumptions
such as whether a threshold denotes resource capacity or whether a hardware
cause code applies outside its original taxonomy context. They already have
proposed nonzero codes in the mapping ConfigMap. The mapping ConfigMap retains
proposed codes for all 268 names, including explicit `"0"` mappings. Other
OpenShift versions, operator updates, and custom rules may introduce more names.

## Review workflow

The CSV records evidence classification and human review separately:

| Column and value | Meaning |
| --- | --- |
| `mappingAssessment=direct` | The rule directly supports the proposed nonzero cause. |
| `mappingAssessment=provisional` | A nonzero cause is proposed, but its meaning or applicability needs judgment. |
| `mappingAssessment=indeterminate` | The proposed code is `"0"`; the rule does not establish a more specific cause. |
| `reviewStatus=not-reviewed` | No human approval is recorded. This is the initial status of all 290 rows. |
| `reviewStatus=approved` | A reviewer accepts the proposed code and rationale. |
| `reviewStatus=changes-requested` | A reviewer requires a revised code or rationale before approval. |

Before deploying the mapping ConfigMap, review each provisional row against
its rule expression, summary, and the cited standard. Mark an accepted row
`approved`; otherwise mark it `changes-requested`, revise the proposal
(including code `"0"` when no specific cause is justified), and review it
again. Because the runtime ConfigMap maps by alert name rather than severity,
all observed rows for one alert name must agree on its final code. Update the
`mappingAssessment` and coverage counts after a reclassification. Update the
mapping ConfigMap when a code changes; editing this evidence CSV alone does
not change runtime behavior. Approval does not automatically make a
`provisional` assessment `direct`.

## ConfigMap format

The proposed installed objects are
`oran-o2ims/oran-o2ims-probable-cause-standard`, with data key
`probable-causes.yaml`, and `oran-o2ims/oran-o2ims-probable-cause-mapping`,
with data key `alert-mappings.yaml`. The review file contains both manifests.
Source manifests under `config/default` must omit the `oran-o2ims-` name prefix
that Kustomize adds. Each payload currently declares `schemaVersion: 1` and
contains only its own section. The
[cause-registry schema](probable-cause-standard.schema.yaml) and
[alert-mapping schema](probable-cause-mapping.schema.yaml) validate them
independently. The loader then checks their cross-ConfigMap references. The
sections are:

| Field | Purpose and v13 traceability |
| --- | --- |
| `schemaVersion` | Version of that payload's format, required in both payloads but versioned independently; not an O-RAN field. |
| `standard` | One shared reference for all codes; collectors expand it into each REST `standardReference` (v13 §3.2.6.2.11). |
| `standard.standardDefinitionOrganization` | Organization for the shared reference: `3GPP`. |
| `standard.standardSpecification` | `TS 28.111, Annex B`, shared by all listed causes. Individual Annex B subsections are omitted because codes are unique within this chosen taxonomy. |
| `standard.versionOrRelease` | Release of the chosen taxonomy: `18.8.0`. |
| `standard.sourceUrl` | Review link to the taxonomy PDF; not an O-RAN field. |
| `standard.probableCauses` | Allowed code-to-description map. Each dictionary response lists the distinct codes used by its definitions plus `"0"` (v13 §3.2.6.2.8). Each entry becomes `probableCauseCode` and `probableCauseDescription` (v13 §3.2.6.2.10). |
| `mapping.defaultProbableCauseCode` | Value the collectors use for an unmapped alert name. The current schema requires `"0"` (Indeterminate); this is our fallback policy, not a field prescribed by v13. |
| `mapping.alertMappings` | One code per alert name, independent of severity or collector. The collector writes it to `alarmAdditionalFields.probableCauseCode`; the alarms pod derives `probableCauseId` from that code. |

All codes are quoted decimal strings. The O-RAN `probableCauseCode` field is a
String. Descriptions and the shared standard reference belong to the
cause-registry ConfigMap; they are not repeated for every alert. The deployed
manifests' Git history tracks revisions, while each ConfigMap has its own
`resourceVersion` for live edits. The two `schemaVersion` values may differ;
each versions its own payload format, not mapping content. A pair is valid when
both formats are supported and their normalized data passes the cross-ConfigMap
code checks.

```yaml
# probable-causes.yaml in the cause-registry ConfigMap
schemaVersion: 1
standard:
  probableCauses:
    '0': Indeterminate
    '321': Heating or Ventilation or Cooling System Problem
    '343': Resource at or Nearing Capacity
---
# alert-mappings.yaml in the mapping ConfigMap
schemaVersion: 1
mapping:
  defaultProbableCauseCode: '0'
  alertMappings:
    BaremetalFanHealth: '321'
    KubePersistentVolumeFillingUp: '343'
    ACMThanosCompactHalted: '0'
```

This is an excerpt; the [review manifests](probable-cause-mapping-review.yaml)
have the complete `standard` section and all 268 alert mappings.
`BaremetalFanHealth`
uses code `"321"` for any severity. The same holds for the other names: the
mapping does not test a severity label. A missing alert name uses
`mapping.defaultProbableCauseCode`, currently required to be `"0"`; an explicit
`"0"` entry records an intentional Indeterminate mapping, not reviewer approval.
The mapping schema requires the `alertMappings` field but accepts
`alertMappings: {}` as an intentional all-Indeterminate mode. After catalog
regeneration, every collected alert name receives
`mapping.defaultProbableCauseCode` (currently `"0"`).
Omitting the field is invalid.

Severity still matters to the **alarm-definition lookup**: the alarms pod
matches a firing alert to a definition using `(alertname, severity)`. An
unobserved severity may therefore lack a matching definition even though its
alert name has a probable-cause mapping. The event's code must then use the
Indeterminate fallback if definition lookup fails.

## Dictionary REST contract

The [M-14 proposal](../o2ims-v13.md#dictionary-rest-contract)
describes the shared dictionary response exposed by Inventory and Cluster.
`alarmAdditionalFields.probableCauseCode` is our implementation-defined public
field, permitted by v13's key-value extension; it is how the alarms pod gets
the code without reading either ConfigMap. The separate required
`probableCauses` list contains each code used by that dictionary's effective
definitions once, plus `"0"`. It is a per-dictionary subset of the registry,
not the full taxonomy. A code shared by several definitions appears once.

The cause-registry ConfigMap's `data.probable-causes.yaml` supplies the
`standard` fields copied into each REST `standardReference`, including
`TS 28.111, Annex B` for every entry. The mapping ConfigMap supplies only
the alert-name-to-code association. The v13 reference is optional, but this
design supplies it. The registry's `standard.sourceUrl` remains a review
link and is not returned as part of `standardReference`.

## Loading and propagation contract

The proposed loader must require both objects and data keys; reject duplicate
YAML keys and unexpected fields in either payload; validate each payload
against its own schema and supported `schemaVersion`; and reject an unknown
mapping code, a missing default code, or an invalid shared standard. Every
mapped code and the default code must be present in
`standard.probableCauses`. Each service rereads both ConfigMaps after either
changes and periodically retries after a failure. On an invalid live pair, it
retains its last valid pair and logs the error; it must not rewrite
definitions with fallback codes. If a pod starts without a valid in-memory
pair, it logs the error, keeps serving the last persisted catalog, and retries
until both payloads validate. An invalid pair alone does not change Pod
readiness. These behaviors still need implementation.

Cluster and inventory services should detect a valid pair, recalculate affected
definitions and dictionaries, retry failed type reconciliations, and invalidate
their REST dictionary caches after successful updates.
The alarms pod then refreshes its lookup maps from those REST responses. Its
fallback for a failed dictionary lookup remains the stable UUID derived from
code `"0"`; the alarms pod does not need to read the ConfigMap itself.

The same alert name means the same cause across CaaS and inventory. This
mapping does not choose an alarm dictionary or an object. Catalog routing still
uses the Prometheus rule group's `type=hardware` and `component=ironic` labels.
At event time, both Ironic labels select the inventory lookup; otherwise the
cluster lookup is used. Producers should use distinct alert names for distinct
conditions that require different causes.

## Selected mapping assessments

| Alert name | Proposed code |
| --- | ---: |
| `BaremetalPowerHealth` | 58 Power Problem |
| `BaremetalFanHealth` | 321 Heating or Ventilation or Cooling System Problem |
| `BaremetalDriveHealth` | 508 Disk problem |
| `BaremetalTemperatureHealth` | 350 Temperature Unacceptable |
| `BaremetalStaleMetrics` | 0 Indeterminate |
| `ClusterLogForwarderOutputErrorRate` | 203 Excessive Error Rate |
| `ClusterLogForwarderRuntimeConfigurationMissingUnmatched` | 307 Configuration or Customizing Error |
| `CollectorHigh403ForbiddenResponseRate` | 203 Excessive Error Rate |
| `HighPtpSyncOffset` | 66 Timing Problem |
| `DiskBufferUsage` | 343 Resource at or Nearing Capacity |
| `ClusterLogForwarderAzureMonitorLogsDeprecation` | 0 Indeterminate |
| `ClusterLogForwarderNotReady` | 0 Indeterminate |
| `CollectorNodeDown` | 0 Indeterminate |
| `CollectorSourceDiscardedLogs` | 0 Indeterminate |
| `KubePersistentVolumeFillingUp` | 343 Resource at or Nearing Capacity |
| `ViolatedPolicyReport` | 0 Indeterminate |

The fan and power health alerts identify affected subsystems but do not
identify an exact failed part; the broad codes reflect that limit. The drive
and temperature codes need further review: code `508` comes from the wireless
systems table, and a temperature sensor's health status does not prove the
measured temperature crossed a limit. `BaremetalStaleMetrics` establishes only
that exporter data stopped arriving.

`CollectorHigh403ForbiddenResponseRate` measures rejected HTTP responses. It
does not establish an unauthorized access attempt, so the proposed code is the
measured Excessive Error Rate rather than a security cause.

The cause names and codes are drawn from
[3GPP TS 28.111 V18.8.0 Annex B](https://www.etsi.org/deliver/etsi_ts/128100_128199/128111/18.08.00_60/ts_128111v180800p.pdf#page=44).
The standard does not assign those codes to Prometheus alert names; the CSV
records our proposed classification rationale.
