# 11 · Service Selection Cheat Sheet

One question per area of AWS, with the services that answer it and a rule of thumb.

| # | Area | Question to ask | Services | Rule of thumb |
| --- | --- | --- | --- | --- |
| 1 | **Compute** | How much do you want to manage? | Lambda, Fargate, ECS, EKS, EC2, Elastic Beanstalk | Work top down. Lambda first, containers next, EC2 when you need the machine |
| 2 | **Storage** | How fast do you need it back? | S3, S3 Glacier, EBS, EFS, AWS Backup | Data you'll never read again shouldn't sit in hot storage. One lifecycle policy is the cheapest win there is |
| 3 | **Database** | What shape is your data? | RDS and Aurora (relational), DynamoDB (key-value at scale), Neptune (relationships), Redshift (analytics), ElastiCache (speed) | Choose by access pattern, not by what your team used last time |
| 4 | **Analytics** | Questions or pipelines? | Athena and Glue (query data already in S3), Kinesis and MSK (streaming), EMR (processing), QuickSight (dashboards) | Try Athena before buying a warehouse. Many teams never needed one |
| 5 | **AI** | Build or train? | Bedrock and AgentCore (build), SageMaker (train), Textract, Comprehend, Transcribe, Rekognition (ready-made) | Most problems need Bedrock and good data, not a custom model |
| 6 | **Networking** | Who can reach what? | VPC, Route 53, API Gateway, Transit Gateway, PrivateLink | Hardest to reverse later. Design the VPC before the first workload lands |
| 7 | **Security** | Who are you, and what can you do? | **Identity:** IAM, IAM Identity Center, Cognito (your app's customers), Directory Service. **Data protection:** KMS, CloudHSM, Secrets Manager, ACM, Macie. **Threats:** GuardDuty, Inspector, Detective, Security Hub. **Edge:** WAF, Shield, Firewall Manager. **Audit and compliance:** CloudTrail, Config, Artifact, Audit Manager | IAM first: if identity is wrong, the attacker just logs in as you and the other tools can't help. Turn on MFA and least privilege before adding detection tools |
