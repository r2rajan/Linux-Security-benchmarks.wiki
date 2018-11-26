Welcome to the Linux-Security-benchmarks wiki!

This site provides automated compliance scripts using openscap assessment tool and an automated xccdf datastream to comply with CIS benchmark for Redhat Enterprise Linux 7 (RHEL 7)

**Modified XCCDF Datastream** <br>
Redhat provides a default datastream "ssg-rhel7-ds.xml" as part of scap-security-guide package. The XCCDF standard provides a vendor neutral way to compose a checklist for assessing computer systems. While the XCCDF specification focuses mainly on the scan, there is also an automated remediation method which defines how to bring the system into compliant state. 

**What's wrong with RHEL 7 security Guide supplied by Redhat** <br>
- Targeted profile for CIS benchmark is not included
- Evaluation/assessment works as expected. 
- Remediation module has multiple bugs i.e automated fix/remediation 
   - Failure to comply with Audits
   - Manual remediation (Prone to failures in Internet scale environments)

**Benefits**<br>
- A custom profile tailored to CIS benchmarks
- Automated remediation of Assessment
- 100% portable across systems (physical/virtual)

**What is Included as part of the distribution**<br>
- Modified Redhat Security Guide (**ssg-rhel7-cis-ds.xml**) based datastream
- Tailored CIS profile and checklist(**CISprofile-tailor.xml**)
- Profile: xccdf_org.cissecurity_profile_server

`[root@redhat-el7 ~]# oscap info /root/CISprofile-tailor.xml`

`Document type: XCCDF Tailoring`

`Imported: 2018-11-25T15:34:14`

`Benchmark Hint: /var/folders/dn/fsp840r17q37_0f493f2cc9h3kfcw5/T/SCAP Workbench-BierVp/ssg-rhel7-ds.xml`

`Profiles:`

**`	Title: CIS Security Benchmark Profile for Red Hat Enterprise Linux 7 `**

**`		Id: xccdf_org.cissecurity_profile_server`**

**SCAP (Security Content Automation Protocol)**

Security Content Automation Protocol (SCAP) is a method for using specific standards to enable the automated vulnerability management, measurement, and policy compliance evaluation of systems deployed in an organization, including 

**Openscap**

OpenSCAP is an implementation of SCAP to enable automated security procedures. The OpenSCAP ecosystem provides multiple tools to assist administrators and auditors with assessment, measurement, and enforcement of security baselines.

**CIS Operating System security Benchmark**

The CIS Benchmarks are distributed free of charge in PDF format to propagate their worldwide use and adoption as user-originated, de facto standards. 

**Pre-requisites**
1. Install openscap 

`yum install openscap`

2. Install openscap scanner

`yum install openscap-scanner`

3. Install openscap utilities

`yum install openscap-utils`

4. Download the XCCDF data stream file and and tailored CIS profile (from this github page) and store them in /root <br>
**XCCDF Data Stream file** - ssg-rhel7-cis-ds.xml<br>
**Tailored - CIS profile** - CISprofile-tailor.xml<br>

**Usage**<br>

**Assessment** <br>

Command to perform as assessment and to generate a HTML report

` oscap xccdf eval --profile xccdf_org.cissecurity_profile_server --report /root/report.html --tailoring-file /root/CISprofile-tailor.xml /root/ssg-rhel7-cis-ds.xml`

**Remediation** <br>

Command performs an assessment and then remediates the failures based on the results of the assessment

` oscap xccdf eval --remediate --profile xccdf_org.cissecurity_profile_server --report /root/report.html --tailoring-file /root/CISprofile-tailor.xml /root/ssg-rhel7-cis-ds.xml`
