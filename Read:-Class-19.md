# Readings: Cloud Detective Controls

[What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

[AWS re:Inforce 2019: Threat Detection on AWS: An Introduction to Amazon GuardDuty (FND216)](https://www.youtube.com/watch?v=czsuZXQvD8E&ab_channel=AmazonWebServices)


## What are some of the IoCs that GuardDuty can detect?
Indicators of Compromise (IoCs): 
* GuardDuty can detect IoCs such as unusual API calls, compromised instances, unauthorized access to AWS resources, and communication with known malicious IP addresses. It also flags activities indicative of account compromise, such as unusual IAM user behavior and unusual instance or account activity patterns.

## What are some of the data sources which GuardDuty can use?
Data Sources: 
* GuardDuty leverages data from various sources including AWS CloudTrail logs, Amazon VPC Flow Logs, and DNS logs. It analyzes these logs to identify patterns of behavior that may indicate malicious activity, such as unusual network traffic, unexpected API calls, and unauthorized access attempts.

## How does GuardDuty use access behavior to spot potential malicious activity?
Access Behavior Analysis: 
* GuardDuty uses access behavior analysis to spot potential malicious activity by establishing a baseline of normal behavior for users and resources within the AWS environment. It then monitors for deviations from this baseline, such as unusual access patterns, unexpected resource configurations, and unauthorized attempts to access sensitive data or services. When anomalies are detected, GuardDuty generates alerts to notify users so they can investigate and respond to potential security threats promptly.