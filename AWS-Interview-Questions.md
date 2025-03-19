


****AWS Load Balancer interview Question**** 



 1. What are the different types of Load Balancers provided by AWS? 
2. When would you choose ALB over NLB or CLB? 
3. How does path-based routing work in an Application Load Balancer?
 4. How does AWS Auto Scaling integrate with Elastic Load Balancing (ELB)? 5. What is a Target Group in ALB/NLB, and how does it work? 
6. What is a Sticky Session in AWS Load Balancers?
 7. How can you secure your Load Balancer? 
8. What are the health checks in Elastic Load Balancer, and how do they work? 9.
 Can you explain Cross-Zone Load Balancing? 
10. How do you monitor and troubleshoot issues with an AWS Load Balancer?
 11. What is SSL/TLS termination, and how is it implemented in AWS ELB?
 12. What happens if one of your Availability Zones fails when using an ELB? 13. How do you configure an AWS Application Load Balancer for WebSocket traffic? 
14. How does the pricing work for AWS Load Balancers?
 15. What is the difference between listener rules and target groups in ALB? 16. What is the purpose of connection draining in AWS ELB (now known as deregistration delay)?
 17. How does a Network Load Balancer achieve low latency?
 18. Can you use an AWS Load Balancer with on-premise resources?
 19. What is the role of AWS Global Accelerator in relation to Elastic Load Balancers? 
20. What are some common error codes you might encounter when using an Application Load Balancer? 
21. How do you configure cross-region load balancing in AWS? 
22. How do you troubleshoot unhealthy targets in an AWS Load Balancer? 23. How does AWS Elastic Load Balancing integrate with AWS Lambda? 
24. How do you handle multi-tenant applications with an Application Load Balancer?
 25. What are the key metrics to monitor in CloudWatch for AWS Load Balancers?
 26. How does Elastic Load Balancer integrate with ECS (Elastic Container Service)? 
27. What is the difference between a Load Balancer and a Reverse Proxy? 
28. How do you implement SSL offloading on an AWS Load Balancer?
 29. What is the role of sticky sessions in a multi-instance architecture, and when should you not use them? 
30. How do you configure HTTPS listener rules in an Application Load Balancer?

### 1. What is the role of IAM roles and policies?
### 2. Can you explain the Terraform plan and its purpose?
### 3. What is AWS Lambda, and how does it work?
### 4. How do you invoke a Lambda function, and where do you configure it?
### 5. Can you describe how Lambda handles scaling and event-based invocations?
### 6. What is Amazon CloudWatch, and have you configured any custom metrics?
### 7. What metrics are available on your CloudWatch dashboard?
### 8. How do you configure CPU utilization on your CloudWatch dashboard?
### 9. How do you attach an SSL certificate to an S3 bucket?
### 10. What type of encryption have you implemented in your project?
### 11. If an S3 bucket has a read-only policy, can you modify objects in the bucket?
### 12. Why did you choose Terraform over Boto3 for infrastructure provisioning?
### 13. What is a Content Delivery Network (CDN), and how does it work?
### 14. Have you created a Jenkins pipeline for your project?
### 15. How do you attach policies to IAM users, either individually or by group?
### 16. What type of deployment strategies are you using in your project?
### 17. Have you used any tools to create customized Amazon Machine Images (AMIs)?
### 18. What is connection draining, and how does it work?
### 19. How does an Elastic Load Balancer (ELB) distribute traffic?
### 20. What is auto-scaling, and how does it work?
### 21. Can you describe the different types of Load Balancers and provide examples?
### 22. What is the maximum runtime for a Lambda function?
### 23. What is the maximum memory size for a Lambda function?
### 24. How can you increase the runtime for a Lambda function?
### 25. What automations have you performed using Lambda in your project?
### 26. Why did you choose Terraform over Boto3 for infrastructure provisioning?
### 27. What modules have you used in your Lambda function?
### 28. Have you created an SNS topic for your project?
### 29. If you've exhausted IP addresses in your VPC, how would you provision new resources?
### 30. What is Groovy, and how is it used in Jenkins?
### 31. Why do you use Groovy in Jenkins, and where do you save Jenkins files?
### 32. What is Ansible, and what is its purpose?
### 33. What language do you use in Ansible?
### 34. Where do you run Terraform code, remotely or locally?
### 35. What is the purpose of access keys and secret keys in AWS?
### 36. What are Terraform modules, and have you used any in your project?
### 37. What environments have you set up for your project?
### 38. Do you use the same AWS account for all environments?
### 39. Do you have separate Jenkins servers for each environment?
### 40. Where do you write and save your Lambda function code?




1️⃣ How do you troubleshoot high latency in an AWS application hosted on EC2 behind an ALB?
✅ Answer:
Check ALB metrics (RequestCount, TargetResponseTime).
Review EC2 instance health (CPU, Memory, Disk IO).
Analyze CloudWatch logs for latency spikes.
Enable AWS X-Ray to trace application requests.
Scale out using Auto Scaling if load is high.
2️⃣ Your Terraform state file is lost, and you have no backup. What do you do?
✅ Answer:
Check if the state is stored in S3 with versioning enabled.
Run terraform refresh to recreate state (if resources exist).
Use terraform import to manually import resources.
Reconstruct resources using terraform show (if the last plan was applied).
3️⃣ How would you enforce security best practices for S3 buckets in a multi-account AWS environment?
✅ Answer:
Block public access at the organization level.
Enforce encryption (SSE-S3, SSE-KMS).
Use IAM policies and bucket policies with least privilege.
Enable AWS Config & Security Hub to detect misconfigurations.
Require MFA Delete for critical buckets.