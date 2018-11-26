**RHEL7 - setting repo_gpgcheck=1 causes yum update to fail**

On RHEL client, yum update fails with error "[Errno 14] HTTPS Error 404 - Not Found", yum was unable to download "repomd.xml.asc" file

This bug is reported here: https://bugzilla.redhat.com/show_bug.cgi?id=1360939

`repo_gpgcheck` will evaluate the signatures of the yum repo metadata.  This setting ensures those who create their own local yum repositories sign their content.  Redhat is not signing repository metadata repodata/repomd.xml which is required by this setting. Red Hat stopped publishing repomd.xml.asc, so the check will fail for all the repositories distributed by Redhat. 




