# Industry-Specific Deployment Proposal Matrix

## Purpose

Translate a prospect's operational problem into a site-specific architecture proposal. A proposal must connect five things:

1. Site and operational context.
2. Aircraft, dock, payload, and communications configuration.
3. Fleet-management, security, and data architecture.
4. Analytics, integrations, and response workflow.
5. Measurable business outcome and validation plan.

The configurations below are **starting hypotheses**, not approved bills of materials. Do not quote hardware, promise compatibility, or commit to performance until the relevant vendor and Solutions Engineering teams validate the exact model, firmware, payload, region, and integration path.

## 1. Mining & Aggregates

| Proposal element | Initial deployment hypothesis | Validation required |
|---|---|---|
| Hardware and dock | Fixed DJI Dock 2 / Dock 3 with a compatible Matrice 3D / 4D RTK configuration for mapping | Confirm aircraft-dock pairing, payload, RTK workflow, environmental limits, local availability, permissions, and site communications |
| Fleet / mission layer | Terrain-aware grid missions and repeatable 3D mission planning | Confirm whether terrain-aware planning and mission migration are supported in the target product version |
| Analytics / agent | Mining Site Management Agent; proposed 20–30 second sampling for routine haul-road and safety checks | Verify agent availability, meaning of “sampling,” latency, supported inputs, and alert semantics |
| Flinks / downstream | Data-processing workflow to Strayos or Pix4D for stockpile and site models | Confirm supported connector, data formats, licensing, processing ownership, and end-to-end data flow |
| KPI hypothesis | Move selected volumetric surveys from bi-weekly to daily; reduce time to detect haul-road issues | Establish baseline survey frequency, accuracy tolerance, operational downtime, and measurable pilot target |

**Discovery questions**
- How often are stockpiles surveyed today, and what is the cost per survey?
- Which decisions depend on volume accuracy and freshness?
- What are the site's GNSS, connectivity, dust, wind, and weather constraints?
- Which systems consume orthomosaics, point clouds, or volume reports?

## 2. Oil, Gas & Refining

| Proposal element | Initial deployment hypothesis | Validation required |
|---|---|---|
| Hardware and dock | Dock-based aircraft with thermal / visual inspection payload; optional gas-sensing payload only if explicitly supported | Verify exact aircraft, dock, sensor compatibility, calibration, hazardous-area restrictions, and whether the aircraft may operate in the intended zone |
| Fleet / security layer | On-premises or restricted-network deployment where required; security controls mapped to customer policy | Verify actual deployment options, network dependencies, data residency, encryption, access controls, audit logs, and certification scope |
| Analytics / agent | Refinery Inspection Agent; proposed 10–15 second sampling with thermal anomaly workflows | Define sample interval precisely; verify model capability, sensor inputs, false-alarm rate, and human review |
| Flinks / downstream | Alarm, mission/log, and inspection-data workflows; possible handoff to customer maintenance systems | Validate connector availability, API scope, log format, retention, and customer-side integration effort |
| KPI hypothesis | Faster identification and triage of thermal / visual anomalies; fewer manual inspections in hazardous areas | Do not promise reduced staffing or avoided incidents. Baseline inspection hours, access constraints, anomaly rates, and time-to-triage |

**Discovery questions**
- Which assets are inspected, at what interval, and under which permit-to-work process?
- Are operations in classified hazardous areas? What are the aircraft and sensor restrictions?
- What inspection evidence must be retained for audit?
- Which alarms require immediate escalation, and who has authority to dispatch a response?

## 3. Electric Utilities & Solar

| Proposal element | Initial deployment hypothesis | Validation required |
|---|---|---|
| Hardware and dock | Multi-site dock deployment for substations, transmission assets, or solar sites | Confirm environmental operating envelope, ingress protection, charging time, aircraft compatibility, power, backhaul, and site civil works |
| Fleet / mission layer | One-to-many fleet operations with scheduled routes and exception-based dispatch | Verify fleet limits, supported concurrency, operator workload, connectivity failover, and console performance under the proposed topology |
| Analytics / agent | Utility / Solar Farm Agent; proposed 15–30 second sweep cadence for defects and encroachment | Verify supported defect classes, sensor resolution, sample semantics, and whether the proposed cadence is operationally realistic |
| Flinks / downstream | Potential UTM, detect-and-avoid, GIS, asset-management, and photogrammetry integrations | Validate each named vendor, connector, API, region, data schema, and customer license |
| KPI hypothesis | Faster post-storm triage and more frequent inspection of selected assets; reduce selected helicopter sorties where safe and approved | “Replace 50–65% of helicopter inspections” is an unvalidated hypothesis. Establish which missions are legally, technically, and operationally substitutable |

**Discovery questions**
- Which asset classes have the highest inspection cost or outage risk?
- What is the current helicopter / crew / vehicle inspection mix?
- What weather, terrain, airspace, and communications constraints apply?
- How are defects prioritized and converted into work orders?

## 4. Critical Infrastructure & Security

| Proposal element | Initial deployment hypothesis | Validation required |
|---|---|---|
| Hardware and payload | Dock-based aircraft with compatible spotlight / speaker or other approved payloads, where operationally justified | Verify aircraft-payload pairing, local rules, payload performance, safety, and privacy requirements |
| Fleet / security layer | Unified operational view connecting drones with alarms and existing CCTV / VMS where supported | Confirm actual UFM capabilities, supported alarm sources, VMS connector scope, and whether third-party systems are licensed |
| Analytics / agent | General Security Agent; proposed 5–10 second sampling and live search for ad-hoc events | Verify sampling definition, latency, supported event types, alert confidence, and operator confirmation workflow |
| Flinks / downstream | Alarm and live-stream workflows to a supported VMS such as Genetec or Milestone | Validate exact connector, supported versions, stream protocol, authentication, and customer environment |
| KPI hypothesis | Reduce time from alarm to visual verification; improve coverage of selected patrol zones | Do not promise removal of 24/7 guard coverage. Measure response time, false alarms, operator workload, and guard-task substitution separately |

**Discovery questions**
- Which alarms currently trigger a human dispatch?
- What is the current alarm-to-verification time?
- Which areas are no-fly, privacy-restricted, or safety-critical?
- What are the CCTV / VMS versions, network segmentation, and retention rules?

## 5. Maritime Ports & Transport

| Proposal element | Initial deployment hypothesis | Validation required |
|---|---|---|
| Hardware and dock | Fixed dock at a berth or approved mobile / vehicle-mounted deployment for corridor operations | Verify whether mobile deployment is supported and safe; confirm vibration, power, connectivity, weather, salt exposure, and operating permissions |
| Fleet / mission layer | Scheduled berth / corridor missions with geofencing and restricted-area controls | Validate mission repeatability, airspace coordination, geofence behavior, and operational handover |
| Analytics / agent | Maritime / Rail / Highway Agent; proposed 10–20 second corridor or berth sampling | Verify agent availability, target detection performance, sensor suitability, and alert timing |
| Flinks / downstream | Potential AIS, maritime traffic, VMS, transport analytics, and UTM feeds | Confirm source data rights, connector availability, update frequency, and correlation accuracy |
| KPI hypothesis | Improve selected corridor / berth monitoring and compliance evidence; reduce time to verify operational events | “Zero external privacy exposure” is not a defensible guarantee. Define privacy controls, data minimization, access, retention, and auditability |

**Discovery questions**
- Which events need to be detected: intrusion, berth occupancy, asset condition, spill, traffic conflict, or something else?
- What AIS / port operating data is available and under what license?
- Which authorities control the airspace and port security environment?
- What privacy, labor, and maritime safety constraints apply?

## Proposal acceptance checklist

- [ ] Prospect's operational problem and current baseline are documented.
- [ ] Exact aircraft, dock, payload, and firmware combination is verified.
- [ ] Site environmental and communications constraints are documented.
- [ ] FlytBase product capabilities are verified for the target release.
- [ ] Every named integration has an owner and validation status.
- [ ] Data flow, hosting, security, retention, and access are reviewed.
- [ ] Regulatory and site permissions are reviewed by qualified personnel.
- [ ] KPI has a baseline, measurement method, target, and time window.
- [ ] ROI separates gross savings, incremental costs, and avoided costs.
- [ ] Solutions Engineering approves the technical design before external delivery.
