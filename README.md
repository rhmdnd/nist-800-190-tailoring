# NIST 800-190 Tailoring Compliance Operator Profiles for OpenShift

This repository provides Compliance Operator TailoredProfiles that evaluate
OpenShift clusters against NIST SP 800-190 (Application Container Security
Guide).

This approach shows how to effectively use existing SCAP rules shipped with the
Compliance Operator and supplement them with CEL-based `CustomRules` that query
Kubernetes and OpenShift API objects directly, enabling checks that are harder
to express with SCAP — such as verifying that every namespace has a
`NetworkPolicy`, that OAuth token lifetimes are configured, or that the cluster
logging operator is installed.

The SCAP-based rules provide value by evaluating OS-level checks for SELinux,
crypto policies, auditd configuration, SSH hardening, and more.

The result is four TailoredProfiles: `nist-800-190-ocp4-cel` (CEL-based
platform API checks), `nist-800-190-ocp4-platform` (existing SCAP rules for
etcd and controller manager), `nist-800-190-ocp4-node` (existing SCAP rules for
kubelet), and `nist-800-190-rhcos4` (existing SCAP rules for host OS hardening).
Each `CustomRule` carries a `control.compliance.openshift.io/NIST-800-190`
annotation so that the corresponding section numbers propagate to
`ComplianceCheckResult` objects.

## Installation (Compliance Operator 1.8.0+)

```bash
oc apply -f subscription.yaml
```

## Usage

```bash
oc apply -k .
oc get compliancecheckresults -n openshift-compliance -w
```

## Control Coverage

Example check counts from a default OpenShift cluster:

| Control | Title | Checks |
|---------|-------|--------|
| 4.1.2 | Image Configuration Defects | 2 |
| 4.1.4 | Embedded Clear Text Secrets | 1 |
| 4.1.5 | Use of Untrusted Images | 3 |
| 4.2.1 | Insecure Connections to Registries | 2 |
| 4.2.2 | Stale Images in Registries | 1 |
| 4.2.3 | Insufficient Authentication and Authorization | 2 |
| 4.3.1 | Unbounded Administrative Access | 4 |
| 4.3.2 | Unauthorized Access | 5 |
| 4.3.3 | Poorly Separated Inter-Container Network Traffic | 1 |
| 4.3.5 | Orchestrator Node Trust | 9 |
| 4.4.2 | Unbounded Network Access from Containers | 2 |
| 4.4.3 | Insecure Container Runtime Configurations | 5 |
| 4.5.1 | Large Attack Surface | 30 |
| 4.5.4 | Improper User Access Rights | 19 |
| 4.5.5 | Host File System Tampering | 10 |

### Controls Without Checks

The following NIST 800-190 Section 4 controls are not covered because they
require organizational processes, external tooling, or hardware capabilities
that cannot be evaluated through automated cluster scanning:

| Control | Title | Reason |
|---------|-------|--------|
| 4.1.1 | Image Vulnerabilities | Requires integration with an external vulnerability scanner (e.g., ACS, Quay) |
| 4.1.3 | Embedded Malware | Requires runtime or image scanning tooling outside the Compliance Operator |
| 4.3.4 | Mixing of Workload Sensitivity Levels | Organizational process for namespace and workload placement policy |
| 4.4.1 | Vulnerabilities within the Runtime Software | Requires external vulnerability scanning of the container runtime |
| 4.4.4 | App Vulnerabilities | Requires application-level vulnerability scanning outside the Compliance Operator |
| 4.4.5 | Rogue Containers | Requires runtime detection tooling to identify unauthorized containers |
| 4.5.2 | Shared Kernel | Inherent to container architecture; mitigated by host OS hardening (4.5.1) |
| 4.5.3 | Host OS Component Vulnerabilities | Requires external vulnerability scanning of the host OS packages |
| 4.6 | Hardware Countermeasures | Physical and firmware controls outside cluster scope |
