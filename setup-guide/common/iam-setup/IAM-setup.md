### Overview

This is a short guide explaining how to setup users in [Identity and Access Management (IAM)] [iam] to manage access to your AWS account for setting up Ephor, managing the Ephor data pipeline and performing analytics on Ephor data.

IAMs gives you fine grained control over the level of permissions each user has in accessing your AWS account. It is wise to limit the permissions to each user to the minimum to enable them to do the job required, so that if those credentials are compromised, the hacker who gains access to them has limited access to your AWS account.

You need to setup different groups / users in IAMs at different stages of your Ephor setup:

[[/setup-guide/images/iam/setup-flow-cropped.png]]

1. [A user to setup Ephor on your AWS account (the *Ephor Installer*)] [install-Ephor]. Create credentials for a user to install Ephor on your AWS account. This user has lots of permissions, as she will need to setup all the relevant collectors, buckets on Amazon S3 and Redshift cluster, if required. 
2. [A user to run the Ephor data pipeline (the *Ephor Operator*)] [operate-Ephor]. *Once* your Ephor stack has been setup, you create a new user with much more limited permissions than those allocated to the user who installed Ephor, and use these credentials for EmrEtlRunner and StorageLoader to manage your data pipeline over time.
3. [A user who uses EMR to crunch Ephor data (the *Ephor Data Scientist*)] [crunch-Ephor-data]. If you have analysts / data scientists who are using EMR to analyse Ephor data, you will need to set them up with their own credentials.

**Disclaimer: Ephor Analytics Ltd will not be liable for any problems caused by the full or partial implementation of these instructions on your Amazon Web Services account. If in doubt, please consult an independent AWS security expert.**

[iam]: http://aws.amazon.com/iam/
[install-Ephor]: Setup-IAM-permissions-for-users-installing-Ephor
[operate-Ephor]: Setup-IAM-permissions-for-operating-Ephor
[crunch-Ephor-data]:  Setup-IAM-permissions-for-a-data-analyst-using-EMR
