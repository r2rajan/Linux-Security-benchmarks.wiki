Welcome to the Linux-Security-benchmarks wiki!

This wiki provides automation scripts using openscap assessment tool and a modified Redhat security guide provided by Redhat to comply with CIS benchmark

Benefits
Automation library for CIS benchmarks that is compatible with SCAP (Security Content Automation Protocol)
- Modified Redhat Security Guide (ssg-rhel7-cis-ds.xml) based datastream
- Tailored CIS profile and checklist(CISprofile-tailor.xml)
- Profile: xccdf_org.cissecurity_profile_server

`[root@redhat-el7 ~]# oscap info /root/CISprofile-tailor.xml`

`Document type: XCCDF Tailoring`

`Imported: 2018-11-25T15:34:14`

`Benchmark Hint: /var/folders/dn/fsp840r17q37_0f493f2cc9h3kfcw5/T/SCAP Workbench-BierVp/ssg-rhel7-ds.xml`

`Profiles:`

`	Title: CIS Security Benchmark Profile for Red Hat Enterprise Linux 7 `

`		Id: xccdf_org.cissecurity_profile_server`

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

4. Download the XCCDF data stream file and and tailored CIS profile (from this github page) and store them in /root
**XCCDF Data Stream file** - 
** Tailored - CIS profile** - 
**Usage**

` oscap xccdf eval --profile xccdf_org.cissecurity_profile_server --report /root/report.html --tailoring-file /root/CISprofile-tailor.xml /root/`
