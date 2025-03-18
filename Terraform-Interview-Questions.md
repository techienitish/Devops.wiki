
### 1. A Terraform apply fails due to a state file lock issue. How would you resolve it?

### 2. Your Terraform deployment created resources in AWS, but some are not being deleted when destroying the infrastructure. What went wrong?

### 3. You need to deploy infrastructure across multiple AWS accounts using Terraform. What’s the best approach?

### 4. A junior engineer accidentally deleted the Terraform state file. How would you recover?

### 5. Your Terraform plan shows unexpected changes even when no code modifications were made. How would you troubleshoot?

### 6. The Terraform execution is slow due to too many dependent modules. How can you optimize it?

### 7. Your Terraform code is failing intermittently due to API rate limits from a cloud provider. How would you handle this?

### 8. You need to enforce strict security policies for infrastructure provisioning with Terraform. How would you achieve this?

### 9. Your Terraform deployment in a multi-cloud environment is facing latency issues. How would you optimize it?

### 10. A Terraform apply failed midway, leaving some resources partially created. How do you fix this while ensuring consistency?

### Terraform Scenario based Question

### 1. Your team uses Terraform to manage cloud infrastructure. One of your teammates accidentally deleted the .tfstate file from their local machine. How will you recover it, and how do you prevent this issue in the future?

### 2. You have been asked to create an infrastructure setup that multiple teams can reuse. How would you design a Terraform module to achieve this? Provide an example of how you’d structure the module and ensure it’s reusable.

### 3. You ran terraform apply, but it failed with an error stating that a specific resource already exists. How would you debug and resolve this issue while ensuring minimal manual intervention?

### 4. Your Terraform-managed AWS infrastructure has drifted from the configuration due to manual changes made by another team. How would you detect and fix this drift using Terraform?

### 5. Your Terraform execution time has significantly increased as your infrastructure grows. What optimizations can you implement to speed up terraform plan and terraform apply?

### 6. Your company needs to manage different environments (dev, staging, production) using Terraform. How would you structure your Terraform configuration to ensure each environment is properly managed and isolated?

### 7. Your team uses Terraform to deploy infrastructure on AWS. How would you ensure sensitive data like API keys, passwords, and database credentials are securely managed in Terraform?

### 8. Your organization wants to integrate Terraform into the CI/CD pipeline. How would you design an automated deployment pipeline that applies Terraform changes safely?

### 9. Multiple engineers are working on the same Terraform project. How does Terraform handle concurrency, and what precautions should be taken to prevent conflicts when applying changes? 

### 10. A recent Terraform deployment introduced a misconfiguration, causing downtime. How would you roll back to a previous stable state while maintaining state consistency?

 In Terraform you create Ec2 instance 1 then you want to create 10 instance how do create


10 Terraform Scenario Questions Every DevOps Engineer Should Know

1) What happens if your state file is accidentally deleted?
Answer: Terraform loses track of all managed infrastructure. On next apply, it will attempt to recreate everything from scratch, potentially causing conflicts with existing resources.

2) What happens if multiple team members run terraform apply simultaneously?
Answer: State file locking fails, risking corrupted state and inconsistent infrastructure. One process succeeds while others error out, potentially leading to drift if not managed properly.

 3) What happens if a resource fails halfway through a terraform apply?
Answer: Terraform leaves successfully created resources running but marks the state as tainted. Subsequent apply operations will attempt to recreate failed resources, but you're left in partial state.

4) What happens when AWS API rate limits are hit during a large terraform apply?
Answer: Operations fail with throttling errors. Terraform retries a few times then fails the apply. Resources created before the limit was hit remain, creating partial deployments.

 5) What happens if terraform plan shows no changes but infrastructure was modified outside Terraform?
Answer: Terraform won't detect the drift until you run terraform refresh or terraform plan -refresh-only. This can lead to unexpected behavior when making future changes.

6) What happens if you delete a resource definition from your configuration?
Answer: On next apply, Terraform will destroy that resource in your infrastructure unless you use terraform state rm to remove it from state first or use lifecycle { prevent_destroy = true }.

7) What happens if a provider API changes between Terraform versions?
Answer: You may encounter compatibility issues and failed plans/applies. Resources might need to be rebuilt or configurations updated to match new API requirements.

 8) What happens if you have circular dependencies in your Terraform modules?
Answer: Terraform will fail to initialize or plan with dependency cycle errors. You'll need to refactor your module structure to break the circular references.

9) What happens if you exceed AWS service quotas during deployment?
Answer: Resources will fail to create with quota exceeded errors. Terraform marks them as failed, and you'll need to request quota increases before retrying the apply.

10) What happens if you lose access to the remote backend storing your state?
Answer: All Terraform operations fail until access is restored. Teams can't collaborate, and changes can't be applied safely. This effectively blocks all infrastructure changes.
