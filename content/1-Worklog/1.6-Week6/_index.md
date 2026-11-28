---
title: "Week 6 Worklog"
date: 2026-10-25
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Week 6 Objectives:

- Learn the core principles of Elastic Load Balancing (ELB) on AWS.
- Understand the role of Amazon EC2 Auto Scaling in enhancing application availability and elasticity.
- Practice provisioning and configuring an Application Load Balancer alongside an Auto Scaling Group.
- Learn how to architect highly available, scalable, and resilient applications on AWS.

### Tasks to be Carried Out This Week:

| Day | Task | Start Date | Completion Date | Reference Material |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Review Amazon RDS concepts from the previous week.<br>- Study Elastic Load Balancing (ELB) fundamentals and the various load balancer types available on AWS. | 19/10/2026 | 19/10/2026 | https://000006.awsfcaj.com/ |
| 3 | - Explore how the Application Load Balancer (ALB) routes traffic.<br>- Practice creating a Target Group and configuring Health Checks for EC2 instances. | 20/10/2026 | 20/10/2026 | https://000006.awsfcaj.com/4-setup-load-balancer/4.1-create-target-group/ |
| 4 | - Learn the fundamentals of Amazon EC2 Auto Scaling.<br>- Create a Launch Template and an Auto Scaling Group.<br>- Configure dynamic scaling policies based on CPU utilization. | 21/10/2026 | 21/10/2026 | https://000006.awsfcaj.com/3-create-launch-template/ |
| 5 | - Deploy an Application Load Balancer.<br>- Register multiple EC2 instances with the Target Group.<br>- Validate traffic distribution across registered EC2 instances. | 22/10/2026 | 22/10/2026 | https://000006.awsfcaj.com/4-setup-load-balancer/ |
| 6 | - Verify end-to-end operation of the Load Balancer and Auto Scaling Group.<br>- Simulate application load to observe Scale Out and Scale In events.<br>- Review weekly concepts and complete the hands-on lab. | 23/10/2026 | 23/10/2026 | https://000006.awsfcaj.com/5-test/ |

### Week 6 Achievements:

- Grasped the purpose of Elastic Load Balancing (ELB) and its role in distributing incoming traffic across multiple EC2 instances.
- Learned the core building blocks of Elastic Load Balancing, including:
  - Application Load Balancer (ALB)
  - Target Group
  - Listener
  - Health Check
- Successfully deployed an Application Load Balancer and configured a Target Group routing traffic to multiple EC2 instances.
- Understood how Health Checks operate and how to monitor the health status of backend EC2 instances behind a Load Balancer.
- Learned the core concepts of Amazon EC2 Auto Scaling and how it automatically adjusts EC2 capacity in response to application demand.
- Successfully provisioned and configured:
  - Launch Template
  - Auto Scaling Group
  - Scaling Policy
- Observed Scale Out and Scale In activities under simulated workload spikes, gaining practical insight into how AWS preserves application performance and high availability.
- Completed all Elastic Load Balancing and Auto Scaling hands-on labs along the Cloud Journey learning path.
- Built a solid foundation for designing highly available, scalable, and fault-tolerant architectures on AWS.