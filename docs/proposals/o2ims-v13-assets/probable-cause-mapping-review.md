# Alarm probable-cause mapping review

The [review manifests](probable-cause-mapping-review.yaml) propose two
ConfigMaps that jointly provide the authoritative probable-cause configuration:
one cause registry and one alert-name mapping. They replace the embedded
candidate and optional ConfigMap extension. The current services do not load
this pair yet.

The [CSV evidence ledger](probable-cause-mapping-review.csv) records each
observed `(alertName, severity)` pair, its rule expression, and the rationale
for the proposed cause. It is review evidence, not a runtime mapping input.
The [M-14 proposal](../o2ims-v13.md#probablecauseid-population-m-14) defines
the ConfigMap format, validation, dictionary REST contract, and change
propagation. The [cause-registry schema](probable-cause-standard.schema.yaml)
and [alert-mapping schema](probable-cause-mapping.schema.yaml) accompany the
review manifests.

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
all observed rows for one alert name must agree on its final code. The same name
also uses that code across Cluster and Inventory; distinct causes require
distinct alert names. Update `mappingAssessment` and coverage counts after a
reclassification. Update the mapping ConfigMap when a code changes; editing
this evidence CSV alone does not change runtime behavior. Approval does not
automatically make a `provisional` assessment `direct`.

## Selected mapping assessments

The [3GPP TS 28.111 V18.8.0 Annex B](https://www.etsi.org/deliver/etsi_ts/128100_128199/128111/18.08.00_60/ts_128111v180800p.pdf#page=44)
defines probable causes, but does not assign them to Prometheus alert names.
The CSV records those proposed assignments and their rationale. These examples
show why some nonzero mappings remain provisional:

| Alert name | Proposed code | Review point |
| --- | --- | --- |
| `BaremetalDriveHealth`, `NodeRAIDDiskFailure` | `508` Disk problem | Confirm that a code from the wireless-systems table applies to O-Cloud disks. |
| `BaremetalTemperatureHealth` | `350` Temperature Unacceptable | Sensor health does not prove that the measured temperature is unacceptable. |
| `NodeBondingDegraded`, `NodeRAIDDegraded` | `519` Lost redundancy | Confirm that this code's original taxonomy scope fits these alerts. |
| `DiskBufferUsage` | `343` Resource at or Nearing Capacity | Confirm that its buffer threshold means the resource is nearing capacity. |
| `SimpleContentAccessNotAvailable` | `356` Underlying Resource Unavailable | Verify that the rule establishes an unavailable dependency. |

The CSV contains all 31 provisional pairs. `BaremetalStaleMetrics` uses
Indeterminate `"0"` because missing metrics do not identify a hardware fault.
`CollectorHigh403ForbiddenResponseRate` uses `"203"` for its measured error
rate; an HTTP 403 alone does not establish an authentication failure.
