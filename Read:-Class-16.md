# Readings: Cloud Identity and Access Management (IAM) with AWS
[Lessons Learned from the Capital One Data Breach (PDF)](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)


## What were the three commands used for the attack?
    Get Credentials: 
      This command obtained security credentials (Access Key and Secret Access Key) for an IAM account named 
      ***-WAF-Role, which had elevated role access to AWS Web Application Firewall (WAF).

    List Buckets: 
      This command listed files and folders (S3 buckets) accessible using the security credentials obtained 
      in the first step.

    Download Files:
      This command used the obtained security credentials to download files from the accessible S3 buckets.

## What misconfiguration of AWS components allowed the attacker to access sensitive data?
* The misconfiguration of AWS components that allowed the attacker to access sensitive data was a misconfigured AWS Web Application Firewall (WAF) along with a weak IAM role. Specifically, the attacker exploited the misconfigured WAF to gain access to the corresponding AWS EC2 instance's metadata using Server-side Request Forgery (SSRF). This allowed them to retrieve temporary credentials associated with a privileged IAM role (***-WAF-Role) that had excessive permissions, including access to sensitive S3 buckets.

## What are two of the AWS Governance practices that could have prevented such attack?

    Reviewing all access paths and permissions from human and non-human identities to data storages (e.g., S3 
    buckets) and using Cloud Infrastructure Entitlement Management (CIEM) solutions to detect over-privileged 
    identities and over-exposed data automatically.

    Ensuring each application, EC2 instance, or autoscaling group has its own IAM role and scoping the 
    permissions of each role to enable access only to the AWS resources required. Additionally, including a 
    "Condition" statement within IAM roles to limit access to known IP addresses or VPC endpoints can enhance 
    security.