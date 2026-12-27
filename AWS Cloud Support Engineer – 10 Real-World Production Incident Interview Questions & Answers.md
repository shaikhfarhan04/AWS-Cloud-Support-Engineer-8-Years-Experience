# **AWS Cloud Support Engineer – 10 Real-World Production Incident Interview Questions & Answers**



Senior L2 / L3 Interview Preparation

8 Years Experience Level



These are practical production scenarios. For each question, prepare to explain:

1. What you investigate first.
2. Which AWS services you check.
3. Which Linux and AWS CLI commands you execute.
4. How you identify the root cause.
5. How you resolve and prevent recurrence.

# **1. Production website suddenly becomes unavailable**

Severity: P1 – Critical

**Interviewer:** Your company's production website suddenly becomes unavailable. How will you troubleshoot it?

### **Possible root causes**

- EC2 instance failure.
- Application service stopped.
- ALB target health failure.
- Security Group or NACL misconfiguration.
- DNS resolution failure.
- RDS connectivity issue.
- Recent application deployment failure.

### **Step-by-step troubleshooting**

**Step 1: Confirm the issue**

Check whether the website is unavailable for everyone or only specific users.

```bash
curl -Iv https://example.com
nslookup example.com
```

**Step 2: Check AWS infrastructure**

```bash
aws ec2 describe-instance-status \
  --include-all-instances \
  --region ap-south-1
```

Check:

- EC2 instance state.
- System status check.
- Instance status check.
- AWS Health events.

**Step 3: Check Load Balancer**

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

Check whether registered targets are healthy.

**Step 4: Check application services**

Connect to EC2 through SSH or SSM.

```bash
sudo systemctl status nginx
sudo systemctl status httpd
sudo ss -tulnp
sudo journalctl -xe
```

**Step 5: Check database connectivity**

```bash
nc -vz <rds-endpoint> 3306
```

**Step 6: Investigate recent changes**

Check CloudTrail, deployment logs and configuration changes.

### **Resolution**

Depending on the root cause:

- Restart a failed application service after collecting logs.
- Correct Security Group or routing configuration.
- Restore healthy ALB targets.
- Roll back a failed deployment.
- Restore database connectivity.

### **Interview-ready answer**

I would approach this incident using a layered troubleshooting methodology.

First, I would confirm the business impact and check whether the website is unavailable globally or only for specific users.

Then I would investigate the DNS resolution, ALB health checks, EC2 instance status and application services.

I would check CloudWatch metrics, application logs and database connectivity to identify the failing component.

I would also review recent deployments and infrastructure changes through CloudTrail.

After identifying the root cause, I would implement the safest corrective action, validate end-to-end application functionality and monitor the environment.

Finally, I would document the incident and prepare an RCA with preventive measures.

# **2. EC2 is running, but SSH is not working**

**Interviewer:** Your EC2 instance shows Running, but you cannot connect using SSH. What will you check?

### **Possible root causes**

1. Security Group blocking port 22.
2. Incorrect public IP.
3. Internet Gateway or route table issue.
4. NACL blocking traffic.
5. SSH service stopped.
6. Incorrect private key or username.
7. OS-level firewall issue.

### **Step-by-step troubleshooting**

**Step 1: Verify instance status**

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxx \
  --query 'Reservations[].Instances[].{State:State.Name,IP:PublicIpAddress,Subnet:SubnetId}'
```

**Step 2: Verify Security Group**

```bash
aws ec2 describe-security-groups \
  --group-ids sg-xxxxxxxx
```

Ensure TCP 22 is allowed from the authorized source IP.

**Step 3: Check route table**

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-xxxxxxxx
```

For public SSH access, verify the Internet Gateway route and public IP assignment.

**Step 4: Test connectivity from your local machine**

```powershell
Test-NetConnection <public-ip> -Port 22
```

**Step 5: If network connectivity works, investigate authentication**

```bash
ssh -vvv -i key.pem ec2-user@<public-ip>
```

**Step 6: If SSH is unavailable, use an alternative**

- AWS Systems Manager Session Manager, if configured.
- EC2 Serial Console, where supported and configured.
- Approved recovery procedures.

### **Understand these SSH errors**

| Error                         | Likely reason                                 |
| ----------------------------- | --------------------------------------------- |
| Connection timed out          | Network path or firewall                      |
| Connection refused            | SSH service not listening or active rejection |
| Permission denied (publickey) | Key or username issue                         |
| Host key verification failed  | Host identity mismatch                        |

### **Interview-ready answer**

I would first distinguish whether the issue is network connectivity or SSH authentication.

I would verify EC2 status checks, public IP, Security Group inbound rules, NACL and subnet routing.

Then I would test port 22 connectivity from my local machine using Test-NetConnection.

If the port is reachable, I would investigate the SSH username, private key permissions and SSH authentication logs.

If SSH is completely unavailable, I would use Systems Manager Session Manager if configured to access the instance and investigate the SSH service.

I would identify the root cause before changing any production network configuration.

# **3. ALB returns HTTP 504 Gateway Timeout**

Common production incident

**Interviewer:** Your application is hosted behind an Application Load Balancer, and users are receiving HTTP 504 errors. How will you identify the root cause?

### **What does HTTP 504 mean?**

A 504 Gateway Timeout generally means the load balancer did not receive the required response from its target within the applicable timeout.

### **Possible root causes**

- Backend application responding slowly.
- Database queries taking too long.
- Network connectivity problems.
- Backend connection timeout.
- Application server resource exhaustion.
- ALB idle timeout configuration.

### **Step-by-step troubleshooting**

**Step 1: Check ALB target health**

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Step 2: Check ALB CloudWatch metrics**

Important metrics:

- HTTPCode_ELB_5XX_Count
- TargetResponseTime
- HealthyHostCount
- UnHealthyHostCount
- RequestCount

**Step 3: Check application server**

```bash
top
free -h
df -h
sudo systemctl status nginx
```

**Step 4: Check backend response time**

```bash
curl -w "\nTime: %{time_total}\n" \
  -o /dev/null -s http://localhost:8080
```

**Step 5: Check database connectivity**

```bash
nc -vz <rds-endpoint> 3306
```

Check MySQL:

```sql
SHOW FULL PROCESSLIST;
SHOW GLOBAL STATUS LIKE 'Threads_connected';
```

**Step 6: Review ALB access logs**

Identify:

- Request processing time.
- Target processing time.
- ALB status code.
- Target status code.

### **Resolution**

If the database is slow, investigate query performance.

If the backend is overloaded, optimize the application or scale capacity.

If the network is failing, investigate routing and Security Groups.

Adjust ALB timeout only when the application legitimately requires longer processing time.

### **Interview-ready answer**

I would first verify the ALB target group health and CloudWatch metrics, especially TargetResponseTime and HTTP 5XX errors.

Then I would investigate the backend EC2 instances and application response time.

I would check CPU, memory, application logs and database connectivity.

I would also review ALB access logs to understand whether the timeout is happening while connecting to the target or while waiting for its response.

Based on the findings, I would optimize the backend, resolve database bottlenecks or correct network connectivity.

I would not simply increase the ALB idle timeout without identifying the underlying cause.

# **4. Application cannot connect to RDS, but RDS status is Available**

**Interviewer:** Your application is unable to connect to the RDS database, but the AWS console shows the database status as Available. What will you investigate?

### **Possible root causes**

- Incorrect RDS endpoint.
- Incorrect username/password.
- RDS Security Group issue.
- Application EC2 Security Group not authorized.
- Incorrect subnet routing.
- Database connection limit reached.
- DNS resolution failure.
- Database user permissions issue.

### **Step-by-step troubleshooting**

**Step 1: Verify RDS details**

```bash
aws rds describe-db-instances \
  --db-instance-identifier <db-instance-id>
```

Check:

- Status.
- Endpoint.
- Port.
- VPC.
- Availability Zone.
- VPC Security Groups.

**Step 2: Verify DNS**

```bash
nslookup <rds-endpoint>
```

**Step 3: Test port connectivity from application EC2**

```bash
nc -vz <rds-endpoint> 3306
```

**Step 4: Check Security Groups**

The RDS Security Group should allow inbound MySQL traffic from the application EC2 Security Group, typically on TCP 3306.

**Step 5: Test database authentication**

```bash
mysql -h <rds-endpoint> -u <username> -p
```

**Step 6: Check database connections**

```sql
SHOW STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'max_connections';
SHOW FULL PROCESSLIST;
```

### **Root cause identification**

| Test result          | Investigation                            |
| -------------------- | ---------------------------------------- |
| DNS fails            | Endpoint or DNS configuration            |
| TCP timeout          | SG, NACL, routing                        |
| Connection refused   | Listener or database availability        |
| Access denied        | Username/password or database grants     |
| Too many connections | Connection pooling and database capacity |

### **Interview-ready answer**

I would first verify the RDS endpoint, port and database status.

Then I would test DNS resolution and TCP connectivity from the application EC2 instance.

If connectivity fails, I would investigate Security Groups, NACLs, route tables and subnet configuration.

If connectivity succeeds but authentication fails, I would check database credentials, user privileges and Secrets Manager configuration.

I would also investigate database connection utilization and application connection pooling.

Finally, I would validate the connection from the application and monitor database health.

# **5. CPU utilization suddenly reaches 100% during business hours**

**Interviewer:** Production EC2 CPU utilization suddenly reaches 100%. What is your troubleshooting approach?

### **Possible root causes**

- Sudden increase in traffic.
- Application process consuming CPU.
- Memory pressure and swapping.
- Infinite loop.
- Inefficient queries.
- Background jobs.
- Insufficient instance capacity.

### **Step-by-step troubleshooting**

**Step 1: Confirm CloudWatch metrics**

Check:

- CPUUtilization.
- NetworkIn.
- NetworkOut.
- StatusCheckFailed.

**Step 2: Connect to EC2**

```bash
top
```

Identify processes consuming the most CPU.

```bash
ps aux --sort=-%cpu | head -10
```

**Step 3: Check system load**

```bash
uptime
vmstat 1 5
```

**Step 4: Review application logs**

```bash
sudo journalctl -u nginx -n 100
```

**Step 5: Investigate traffic**

Check ALB RequestCount and request patterns.

**Step 6: Apply resolution**

- Optimize the responsible process.
- Investigate expensive database queries.
- Scale horizontally using Auto Scaling if necessary.
- Increase instance size if justified.
- Configure CloudWatch alarms.

### **Interview-ready answer**

I would first correlate the CPU spike with CloudWatch metrics and identify when the issue started.

Then I would connect to the EC2 instance and use top and ps commands to identify the process consuming the highest CPU.

I would investigate application logs, traffic patterns and database queries to understand whether the issue is workload-related or caused by an application defect.

For immediate service stability, I would consider scaling capacity based on the impact and available architecture.

After restoring performance, I would optimize the application and configure appropriate monitoring and Auto Scaling policies.

# **6. S3 is returning AccessDenied**

**Interviewer:** A developer reports that the application receives AccessDenied while accessing an S3 bucket. How will you resolve it?

### **Possible root causes**

1. IAM role missing permissions.
2. Bucket policy explicit deny.
3. KMS key permission issue.
4. SCP restriction.
5. Permission boundary.
6. Wrong AWS account or role.
7. Object-level permission mismatch.

### **Step-by-step troubleshooting**

**Step 1: Identify the caller**

```bash
aws sts get-caller-identity
```

**Step 2: Verify bucket policy**

```bash
aws s3api get-bucket-policy \
  --bucket <bucket-name>
```

**Step 3: Check public access configuration**

```bash
aws s3api get-public-access-block \
  --bucket <bucket-name>
```

**Step 4: Check IAM role**

```bash
aws iam get-role \
  --role-name <role-name>
```

**Step 5: Check object encryption**

```bash
aws s3api head-object \
  --bucket <bucket-name> \
  --key <object-key>
```

**Step 6: Investigate KMS**

```bash
aws kms describe-key \
  --key-id <key-id>
```

**Step 7: Review CloudTrail**

Find the failed API request, identity and error message.

### **Resolution**

Grant only the required permissions.

Examples:

- `s3:GetObject`
- `s3:PutObject`
- `s3:ListBucket`
- `kms:Decrypt`
- `kms:GenerateDataKey`

Remember that bucket-level and object-level permissions use different resource ARNs.

### **Interview-ready answer**

I would first identify the IAM identity used by the application through STS get-caller-identity.

Then I would inspect the IAM role policy, bucket policy, permission boundary and any organizational SCP restrictions.

If the bucket uses SSE-KMS encryption, I would also validate the KMS key policy and required permissions.

I would correlate the failure with CloudTrail to identify the exact denied API operation.

After identifying the missing permission or explicit deny, I would implement the minimum required access and validate the application operation.

# **7. Private EC2 instance cannot access the internet**

**Interviewer:** Your EC2 instance is running in a private subnet and cannot access the internet. How will you troubleshoot it?

### **Understand the architecture first**

[Lab Architecture :: Amazon CloudOps Networking Workshop](https://images.openai.com/static-rsc-4/MmCZ5v2GEbSLN9QqHYyrIwHOOgfnfsUJWEBp6vutX1oRYKtrnj2SDyv2uDjVYGmwUtRX_y5roN-LxFBHtQaeMkYaiTy53Sv0ln4AzNpszIZKqIeyFA9rpqUAj9r4X-JDzRm4w3awrYBAvCqngYmDcnmjE6Ye7bkitfKEMuA3d_Q?purpose=inline)

[network-workshop.aws-cloudops.com](https://network-workshop.aws-cloudops.com/lab_diagram.html?utm_source=chatgpt.com)

A typical architecture:

- Public subnet contains NAT Gateway.
- Private subnet contains application EC2.
- NAT Gateway has an Elastic IP.
- Public route table routes internet traffic to IGW.
- Private route table routes internet traffic to NAT Gateway.

### **Step-by-step troubleshooting**

**Step 1: Identify the subnet**

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxx \
  --query 'Reservations[].Instances[].SubnetId'
```

**Step 2: Check private route table**

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-xxxxxxxx
```

Expected route:

```plaintext
0.0.0.0/0 -> nat-xxxxxxxx
```

**Step 3: Check NAT Gateway**

```bash
aws ec2 describe-nat-gateways \
  --nat-gateway-ids nat-xxxxxxxx
```

**Step 4: Check public route table**

Expected route:

```plaintext
0.0.0.0/0 -> igw-xxxxxxxx
```

**Step 5: Test DNS and outbound connectivity**

```bash
nslookup amazon.com
curl -Iv https://amazon.com
```

**Step 6: Check network restrictions**

Investigate:

- Security Group egress.
- NACL inbound/outbound.
- NAT Gateway availability.
- Subnet routes.
- DNS configuration.

### **Interview-ready answer**

I would first confirm that the EC2 instance is running in a private subnet.

Then I would inspect its associated route table and verify that the default route points to a healthy NAT Gateway.

I would also verify that the NAT Gateway is deployed in a public subnet with a route to the Internet Gateway and an Elastic IP.

Next, I would check Security Group egress rules, NACL rules and DNS resolution.

Finally, I would test outbound connectivity using curl and confirm that the instance can access the required external services.

# **8. Application works in one Availability Zone but fails in another**

**Interviewer:** Your application is working in AZ-A but failing in AZ-B. What will you investigate?

### **Possible root causes**

- Subnet-specific routing issue.
- Different Security Group configuration.
- Missing NAT Gateway route.
- Different application configuration.
- Unhealthy EC2 instance.
- Availability Zone-specific resource capacity.
- Missing ALB target registration.
- Database or dependency connectivity issue.

### **Step-by-step troubleshooting**

**Step 1: Identify EC2 instances and Availability Zones**

```bash
aws ec2 describe-instances \
  --filters Name=tag:Environment,Values=production \
  --query 'Reservations[].Instances[].{ID:InstanceId,AZ:Placement.AvailabilityZone,IP:PrivateIpAddress,State:State.Name}'
```

**Step 2: Compare subnet configurations**

```bash
aws ec2 describe-subnets \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Step 3: Compare route tables**

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Step 4: Check target health**

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Step 5: Check application logs on both instances**

```bash
sudo systemctl status nginx
sudo journalctl -u nginx -n 100
```

**Step 6: Compare application dependencies**

Check RDS, EFS, DNS, NAT Gateway and other services.

### **Interview-ready answer**

I would compare the infrastructure configuration between both Availability Zones.

I would verify subnet routing, Security Groups, NACLs, EC2 health and application configuration.

Then I would check the ALB target group to identify whether the instance in the failing AZ is registered and passing health checks.

I would also test connectivity to shared dependencies such as RDS and EFS.

Once the configuration difference is identified, I would correct it and validate application availability across both Availability Zones.

I would also review the architecture to ensure that the application is designed for multi-AZ resilience.

# **9. AWS monthly bill suddenly increases**

**Interviewer:** Your AWS monthly bill has suddenly increased by 40%. How will you identify the source?

### **Possible root causes**

- Additional EC2 instances.
- Oversized EC2 resources.
- NAT Gateway data processing.
- EBS unattached volumes.
- Increased S3 storage.
- Data transfer charges.
- CloudWatch Logs ingestion.
- RDS instance scaling.
- Unused load balancers.

### **Step-by-step troubleshooting**

**Step 1: Open AWS Cost Explorer**

Analyze:

- Cost by service.
- Cost by region.
- Cost by usage type.
- Daily cost trends.

**Step 2: Use AWS CLI**

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-12-01,End=2027-01-01 \
  --granularity DAILY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

**Step 3: Identify EC2 resources**

```bash
aws ec2 describe-instances \
  --filters Name=instance-state-name,Values=running
```

**Step 4: Check EBS volumes**

```bash
aws ec2 describe-volumes \
  --filters Name=status,Values=available
```

**Step 5: Check NAT Gateway**

Review:

- BytesInFromSource.
- BytesOutToDestination.
- BytesInFromDestination.
- BytesOutToSource.
- ErrorPortAllocation.

**Step 6: Check CloudWatch Logs**

Review log ingestion and storage.

**Step 7: Identify cost optimization opportunities**

- Right-size instances.
- Remove confirmed unused resources.
- Apply appropriate storage lifecycle policies.
- Optimize data transfer.
- Review Savings Plans or Reserved Instances where appropriate.

### **Interview-ready answer**

I would first use AWS Cost Explorer to compare the current month's cost with the previous month.

I would group the charges by AWS service, region and usage type to identify which service caused the increase.

Then I would investigate resource-level usage, including EC2 instances, EBS volumes, NAT Gateways, RDS, S3 and CloudWatch Logs.

I would also review recent infrastructure changes through CloudTrail to identify newly provisioned resources or configuration changes.

After identifying the source, I would implement cost optimization measures without affecting production availability.

Finally, I would configure AWS Budgets and cost anomaly monitoring to detect similar issues early.

# **10. EKS deployment is successful, but the application is not accessible**

**Interviewer:** Your Kubernetes deployment is successful, all pods are Running, but users cannot access the application. What will you check?

### **Possible root causes**

- Service selector mismatch.
- No endpoints.
- Incorrect Service port or targetPort.
- Ingress misconfiguration.
- AWS Load Balancer Controller failure.
- ALB target health issue.
- Security Group or routing problem.
- DNS issue.

### **Step-by-step troubleshooting**

**Step 1: Check Kubernetes pods**

```bash
kubectl get pods -A
kubectl get deployment
kubectl describe deployment <deployment-name>
```

**Step 2: Check services**

```bash
kubectl get svc
kubectl describe svc <service-name>
```

**Step 3: Check endpoints**

```bash
kubectl get endpoints <service-name>
```

If no endpoints are available, investigate service selectors and pod readiness.

**Step 4: Check application logs**

```bash
kubectl logs <pod-name>
```

**Step 5: Check Ingress**

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name>
```

**Step 6: Check AWS Load Balancer Controller**

```bash
kubectl get pods -n kube-system
kubectl logs -n kube-system deployment/aws-load-balancer-controller
```

**Step 7: Check ALB target health**

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Step 8: Test connectivity**

```bash
kubectl port-forward svc/<service-name> 8080:80
```

In another terminal:

```bash
curl -I http://localhost:8080
```

### **Interview-ready answer**

I would troubleshoot the application from the Kubernetes layer towards the AWS networking layer.

First, I would verify pod readiness, deployment status and application logs.

Then I would inspect the Kubernetes Service and endpoints to ensure that traffic is correctly routed to the application pods.

Next, I would verify the Ingress configuration and AWS Load Balancer Controller.

I would inspect the ALB listener, target group health, Security Groups and network connectivity.

Finally, I would test the application internally using port-forwarding and externally through the ALB DNS name.

This approach helps isolate whether the issue is in the application, Kubernetes Service, Ingress or AWS networking layer.

# **Part G – Quick revision sheet**

## **11. Which AWS service or tool should you check first?**

| Incident                    | First investigation            |
| --------------------------- | ------------------------------ |
| Website unavailable         | Route 53 / ALB / EC2           |
| SSH timeout                 | Security Group / NACL / route  |
| HTTP 504                    | ALB metrics / backend latency  |
| RDS connection failure      | DNS / TCP / Security Group     |
| CPU 100%                    | CloudWatch / Linux `top`       |
| S3 AccessDenied             | STS / IAM / bucket policy      |
| Private EC2 internet issue  | Route table / NAT Gateway      |
| One AZ failure              | Subnet / route / target health |
| AWS bill increased          | Cost Explorer                  |
| EKS application unavailable | Pods / Services / Ingress      |

## **12. Your live interview practice**

Now let's practise these as an actual senior AWS Cloud Support Engineer technical interview.

**AWS incident assessment**

10 questions

Choose the best first troubleshooting action for each incident.

**1. Your production website suddenly becomes unavailable. What will you check first?**

Immediately reboot all EC2 instances

Check impact, DNS, ALB health and infrastructure metrics

Delete and recreate the ALB

Increase EC2 instance size immediately

**2. EC2 is running, but SSH connection times out. What is the most relevant first investigation?**

Check RDS connections

Check Security Group, NACL and network routing

Restart MySQL

Increase EC2 CPU

**3. ALB returns 504. Which metric is especially useful?**

S3 BucketSizeBytes

RDS FreeStorageSpace only

ALB TargetResponseTime

EC2 InstanceType

**4. RDS is Available but the application cannot connect. What should you test?**

Only CPU utilization

DNS resolution and TCP connectivity from the application host

Only S3 bucket policy

Only EC2 instance type

**5. EC2 CPU reaches 100%. What should you do?**

Immediately terminate the instance

Identify high-CPU processes and correlate with CloudWatch

Delete CloudWatch alarms

Disable the application

**6. S3 returns AccessDenied. What should you identify first?**

EC2 instance size

The caller identity and denied API action

ALB idle timeout

Subnet CIDR

**7. Private EC2 cannot access the internet. What route should you verify?**

Private subnet default route to NAT Gateway

Route to an unrelated VPC

RDS endpoint

ALB listener port only

**8. Application works in AZ-A but fails in AZ-B. What should you compare?**

Only instance names

Subnet routes, SGs, NACLs and target health

Only S3 storage class

Only IAM usernames

**9. AWS costs suddenly increase. Where should you begin?**

Immediately delete all resources

Cost Explorer grouped by service and usage type

Disable billing alerts

Reboot EC2

**10. EKS pods are Running but users cannot access the application. What should you inspect?**

Only node CPU

Service endpoints, Ingress and ALB target health

Only IAM password

Only Docker image size

Submit answers (0/10)

**My advice:** Practise explaining each answer aloud in 2–3 minutes. For an experienced cloud support role, the interviewer wants to hear your investigation sequence, commands, root cause reasoning, safe resolution and RCA—not just AWS service definitions.
