IF YOY HAVE GIVEN A CHANGE TO DESIGN CICD PIPELINE FOR NEW PROJECT, HOW WOULD YOU DO IT. 


Generally a Pipeline comprises of these 5 components, and they play a part how you design your pipeline.

CI/CD Orchestration tool
Source Code Management (SCM)
Branching Strategy
Runners/Agents
Deployment Strategy

* CI/CD Orchestration tool : Which tool be perfect for your Project setup ?
* Source Code Management : GitHub, GitLab,
* Branching Strategy : 
* Runners/Agents: All pipelines has to be run on some server. There are 2 forms of runners, Dedicated runner and Container based runner.
                  **Dedicated runners** are VMs that is used by all pipelines. It reuses the same workspace. Generally these are the less 
                  favoured way of running pipeline because you need to ensure you have the necessary tools in the VM.

                  **Container based runners** are cleaner and consistent approach as it retains the clean slate of the image each time you run the jobs.


* Deployment Strategy :  In short, a deployment strategy measns how an application or other product should be released live into production

                  Blue - green deployment
                  Canary Dep
                  Rolling Updates