# **AWS Cloud Support Engineer – 8 Years Experience**

PRODUCTION TROUBLESHOOTING & INTERVIEW PREPARATION GUIDE

100 real-world scenarios

Advanced / L2 / L3

AWS + Linux + Networking

This guide is designed to prepare you for senior-level AWS Cloud Support, Cloud Operations, Infrastructure Support, and DevOps Support Engineer interviews.

The focus is not just knowing AWS services. It is being able to investigate production incidents, identify root causes, restore services, communicate with application teams, and prevent incidents from happening again.

## **1. Guide contents**

| Module | Domain                                    | Scenarios |
| ------ | ----------------------------------------- | --------- |
| 1      | EC2 and Linux troubleshooting             | 1–15      |
| 2      | VPC and networking                        | 16–27     |
| 3      | Load Balancer and Auto Scaling            | 28–37     |
| 4      | RDS and database troubleshooting          | 38–47     |
| 5      | S3 and storage                            | 48–55     |
| 6      | IAM and security                          | 56–65     |
| 7      | CloudWatch and monitoring                 | 66–73     |
| 8      | Route 53, DNS and SSL                     | 74–80     |
| 9      | EKS, Docker and Kubernetes                | 81–90     |
| 10     | CI/CD, backup, disaster recovery and cost | 91–100    |

Each scenario includes:

1. Production incident description.
2. Possible root causes.
3. Step-by-step troubleshooting.
4. Linux commands.
5. AWS CLI commands.
6. Interview-ready explanation.
7. Resolution and preventive action.

## **2. Standard production incident troubleshooting methodology**

Before looking at the individual scenarios, learn this process. It is important in almost every senior-level interview.

## **Production incident workflow**

1. **Incident identification**

   Understand the reported issue, error message, affected service and time of occurrence.
2. **Impact assessment**

   Identify affected applications, users, Availability Zones and business services.
3. **Initial investigation**

   Check AWS Health, CloudWatch, EC2 status, application logs and network connectivity.
4. **Root cause analysis**

   Investigate compute, storage, networking, permissions, database and application dependencies.
5. **Service restoration**

   Apply the safest corrective action, following change-management procedures.
6. **Validation**

   Verify application health, infrastructure metrics, connectivity and user access.
7. **RCA and prevention**

   Document root cause, resolution, timeline, preventive actions and monitoring improvements.

**Important interview principle:** Do not immediately reboot an EC2 instance, restart a database, or modify a Security Group. First collect evidence, understand the impact and choose the least disruptive remediation.

# **Part A – 100 production troubleshooting scenarios**

## **Module 1: EC2 and Linux troubleshooting (1–15)**

[Unexpected High CPU Utilization on Production EC2 Instance - DEV Community](https://images.openai.com/static-rsc-4/k_KSDJhKWj3y1tFc34W1rzlFJVg7RAV3feAg_OlZqpfmEFpVBQEUqaZuqhoiRhLDwS-Ukg_tojPg5ivkqV31RSJ3uD4RPQNLlFkbzgsj32e3QsSpa5hiWUBk8siSDW07SDgNb3dDgVLE2TGvw8S4LSER8ueT5DKzI5XTbO-01iw?purpose=inline)

[dev.to](https://dev.to/sameerimtiaz/cloud-engineers-journal-unexpected-high-cpu-utilization-on-production-ec2-instance-jb0?utm_source=chatgpt.com)

### **Scenario 1. EC2 instance is running but application is inaccessible**

**Incident:** Users report that the production website is unavailable, but the EC2 instance shows `Running`.

**Possible root causes:**

- Nginx or Apache service stopped.
- Application process crashed.
- Security Group blocks application traffic.
- Application is listening on the wrong port.
- Disk or memory exhaustion.

**Step-by-step solution:**

1. Check EC2 status checks.
2. Verify Security Group inbound rules.
3. Connect through SSH or Systems Manager.
4. Check application service.
5. Verify the listening port.
6. Check application logs.
7. Test locally using curl.
8. Restore the service and validate external access.

**Linux commands:**

```bash
sudo systemctl status nginx
sudo systemctl restart nginx
sudo ss -tulnp
sudo journalctl -u nginx -n 100
curl -I http://localhost
```

**AWS CLI:**

```bash
aws ec2 describe-instance-status \
  --instance-ids i-xxxxxxxx \
  --include-all-instances \
  --region ap-south-1

aws ec2 describe-security-groups \
  --group-ids sg-xxxxxxxx \
  --region ap-south-1
```

**Interview answer:**

"I would first verify the EC2 instance health and status checks. Since the instance is running, I would investigate the application layer, network connectivity and Security Group rules. I would check the web server service, listening ports and logs. Once I identify the failure, I would restore the service and verify access from outside the instance."

### **Scenario 2. EC2 SSH connection timeout**

**Incident:** Unable to connect to EC2 using SSH.

**Root causes:** Incorrect Security Group, missing route, incorrect public IP, NACL restrictions, Internet Gateway issue.

**Steps:**

1. Verify instance state and public IP.
2. Check inbound TCP port 22.
3. Check subnet route table.
4. Verify Internet Gateway attachment.
5. Check NACL inbound and outbound rules.
6. Verify SSH service and OS firewall.
7. Try Systems Manager Session Manager if configured.

```bash
# Linux client
ssh -vvv -i key.pem ec2-user@<public-ip>
nc -vz <public-ip> 22

# AWS CLI
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxx \
  --query 'Reservations[].Instances[].{State:State.Name,IP:PublicIpAddress,SG:SecurityGroups}'

aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-xxxxxxxx
```

**Interview answer:** "I would isolate whether the problem is on the client side, network path, Security Group, NACL or operating system. I would use verbose SSH output and AWS networking configuration to identify the failing layer."

### **Scenario 3. EC2 CPU utilization reaches 100%**

**Incident:** Application becomes slow during business hours.

**Root causes:** High traffic, CPU-intensive process, infinite loop, malware, inefficient application or insufficient instance capacity.

**Steps:**

1. Check CloudWatch CPUUtilization.
2. Connect using SSM or SSH.
3. Identify processes consuming CPU.
4. Check application logs.
5. Correlate CPU spikes with traffic.
6. Optimize application or scale capacity.
7. Configure CloudWatch alarms and Auto Scaling if appropriate.

```bash
top
htop
ps aux --sort=-%cpu | head
uptime
vmstat 1 5
```

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-xxxxxxxx \
  --statistics Average Maximum \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

**Interview answer:** "I would correlate CloudWatch CPU metrics with operating system process utilization and application logs. I would identify whether the issue is traffic-related or process-related before deciding between application optimization, vertical scaling or horizontal scaling."

### **Scenario 4. EC2 disk space reaches 100%**

**Root causes:** Large log files, temporary files, application-generated files, Docker images or unused backups.

**Steps:**

1. Check filesystem utilization.
2. Identify the largest directories.
3. Inspect logs and temporary files.
4. Clean up only approved unnecessary data.
5. Extend EBS volume if required.
6. Expand the partition and filesystem.
7. Configure disk utilization monitoring.

```bash
df -h
df -i
sudo du -xhd1 /var 2>/dev/null | sort -h
sudo journalctl --disk-usage
sudo lsof +L1
lsblk
```

```bash
aws ec2 describe-volumes \
  --volume-ids vol-xxxxxxxx \
  --query 'Volumes[].{Size:Size,State:State,Type:VolumeType}'
```

For an EBS expansion, use `aws ec2 modify-volume`, then grow the partition/filesystem with the appropriate commands for the device and filesystem type.

**Interview answer:** "I would identify whether disk exhaustion is caused by logs, application data or filesystem issues. I would not delete files blindly. I would clean up approved data, extend EBS where necessary and implement disk usage alarms."

### **Scenario 5. EC2 memory utilization is high**

**Root causes:** Memory leaks, excessive application processes, caching, insufficient RAM.

```bash
free -h
top
ps aux --sort=-%mem | head
vmstat 1 5
cat /proc/meminfo
```

```bash
aws cloudwatch get-metric-statistics \
  --namespace CWAgent \
  --metric-name mem_used_percent \
  --dimensions Name=InstanceId,Value=i-xxxxxxxx \
  --statistics Average Maximum \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

**Resolution:** Identify the process, investigate memory leaks, optimize memory usage, or scale the instance. Install/configure CloudWatch Agent if memory metrics are not available.

**Interview answer:** "I would compare memory utilization with process-level consumption, swap usage and application logs. I would identify the process responsible and determine whether the issue requires application optimization or additional memory."

### **Scenario 6. EC2 instance status check failed**

**Root causes:** Underlying hardware issues, network problems, OS kernel failure or boot problems.

```bash
sudo journalctl -b -p err
sudo dmesg -T | tail -100
sudo systemctl --failed
```

```bash
aws ec2 describe-instance-status \
  --instance-ids i-xxxxxxxx \
  --include-all-instances \
  --region ap-south-1
```

**Steps:** Identify whether the system check or instance check failed, inspect console output, review AWS Health events, use recovery where supported, and consider a controlled stop/start or recovery procedure.

**Interview answer:** "I distinguish between system status check failures and instance status check failures. System failures may indicate AWS infrastructure issues, while instance failures can indicate operating system or network configuration problems."

### **Scenario 7. EC2 instance is stuck in stopping state**

Investigate:

- Pending EBS operations.
- Instance lifecycle events.
- Underlying infrastructure issues.
- AWS API response and instance state transitions.

```bash
aws ec2 describe-instances \
  --instance-ids i-xxxxxxxx

aws ec2 describe-instance-status \
  --instance-ids i-xxxxxxxx \
  --include-all-instances
```

**Resolution:** Wait for the transition, inspect AWS Health, and escalate to AWS Support if the instance remains stuck. Avoid force-stop unless standard recovery options have been exhausted and data risks are understood.

**Interview answer:** "I would first investigate the lifecycle state and AWS infrastructure events. I would assess the impact and avoid forceful actions until I understand the possible data and filesystem consequences."

### **Scenario 8. EC2 cannot access the internet**

**Root causes:** Missing Internet Gateway or NAT Gateway, incorrect route, DNS problem, NACL or Security Group restrictions.

```bash
ip route
ip addr
curl -Iv https://aws.amazon.com
getent hosts aws.amazon.com
```

```bash
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx

aws ec2 describe-nat-gateways \
  --filter Name=vpc-id,Values=vpc-xxxxxxxx
```

**Steps:** Determine whether the instance is public or private, verify routing, confirm NAT/IGW configuration, check DNS and outbound network policies.

**Interview answer:** "I would first identify whether the EC2 instance is in a public or private subnet. For public instances, I would verify Internet Gateway routing and public IP assignment. For private instances, I would verify NAT Gateway routing or an appropriate VPC endpoint."

### **Scenario 9. EC2 application service is failing after reboot**

```bash
sudo systemctl --failed
sudo systemctl status <service>
sudo journalctl -u <service> -b
sudo systemctl is-enabled <service>
```

```bash
aws ec2 get-console-output \
  --instance-id i-xxxxxxxx \
  --latest
```

**Root causes:** Service not enabled at boot, invalid environment variables, dependency not available, filesystem not mounted.

**Resolution:** Correct startup dependencies, environment configuration and systemd settings; enable the service and test reboot behavior during an approved maintenance window.

**Interview answer:** "I would investigate boot logs and service dependencies. I would identify why the service did not start automatically and correct the systemd configuration rather than simply restarting it each time."

### **Scenario 10. EC2 instance suddenly reboots**

Investigate:

- CloudTrail API activity.
- AWS scheduled events.
- Operating system reboot logs.
- Kernel panic or out-of-memory events.
- Automation or patch-management jobs.

```bash
last -x | head -20
sudo journalctl --list-boots
sudo journalctl -b -1 -p err
sudo grep -iE 'panic|oom|reboot' /var/log/messages
```

```bash
aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=i-xxxxxxxx \
  --max-results 50
```

**Interview answer:** "I would correlate the reboot timestamp with CloudTrail, AWS Health and OS logs. This helps distinguish an administrator-triggered reboot, scheduled maintenance, kernel failure or resource exhaustion."

### **Scenario 11. EC2 cannot connect to another EC2 instance**

```bash
nc -vz <destination-private-ip> 8080
ip route
traceroute <destination-private-ip>
```

```bash
aws ec2 describe-security-groups \
  --group-ids sg-source sg-destination

aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Resolution:** Verify source and destination Security Groups, NACLs, route tables, listening ports and application binding addresses.

### **Scenario 12. EC2 instance is slow even though CPU is low**

**Possible causes:** EBS latency, memory pressure, disk I/O, network bottlenecks, application locks.

```bash
iostat -xz 1 5
vmstat 1 5
free -h
df -h
```

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name StatusCheckFailed \
  --dimensions Name=InstanceId,Value=i-xxxxxxxx \
  --statistics Maximum \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

Also examine EBS `VolumeQueueLength`, read/write latency, throughput and burst balance where applicable.

**Interview answer:** "Low CPU does not necessarily mean healthy performance. I would investigate memory, disk I/O, EBS latency, network metrics and application response time."

### **Scenario 13. EC2 instance cannot mount EFS**

```bash
df -h
mount | grep efs
sudo journalctl -xe
nc -vz <efs-mount-target-ip> 2049
```

```bash
aws efs describe-file-systems
aws efs describe-mount-targets \
  --file-system-id fs-xxxxxxxx
```

**Root causes:** Missing mount targets, incorrect Security Groups, DNS resolution issues, NFS connectivity or IAM authorization.

**Resolution:** Verify mount target availability in the required Availability Zones, allow NFS TCP 2049 and validate the mount configuration.

### **Scenario 14. EC2 instance becomes unreachable after Security Group modification**

**Steps:**

1. Check the most recent Security Group changes.
2. Verify SSH/RDP inbound access.
3. Confirm the source IP is correct.
4. Check NACL and routes.
5. Restore the previous approved rule if required.
6. Validate connectivity.

```bash
aws ec2 describe-security-group-rules \
  --filters Name=group-id,Values=sg-xxxxxxxx

aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=ResourceName,AttributeValue=sg-xxxxxxxx
```

**Interview answer:** "I would correlate the connectivity failure with recent network changes. I would inspect CloudTrail to identify who modified the Security Group and restore only the necessary authorized access."

### **Scenario 15. EC2 Auto Recovery is not working**

**Root causes:** Unsupported instance configuration, recovery alarm not configured, missing IAM permissions or recovery action not supported.

```bash
aws cloudwatch describe-alarms \
  --alarm-name-prefix ec2-recovery

aws ec2 describe-instance-status \
  --instance-ids i-xxxxxxxx \
  --include-all-instances
```

**Resolution:** Verify instance recovery support, CloudWatch alarm configuration, alarm action and notification delivery. Test the recovery mechanism in a controlled environment.

**Interview answer:** "I would validate whether the instance type supports recovery, check the CloudWatch recovery alarm and confirm the alarm action is correctly configured."

## **Module 2: VPC and networking troubleshooting (16–27)**

[If AWS Networking Confuses You — This Guide Is Your Missing Map | by Muhammad Shahbaj | Medium](https://images.openai.com/static-rsc-4/yuF0NBA9405e4do5FU7fAW3dvBFHDQ69ZK3P0FaDT_mD886EmJVuvT1Tvi4b4HWen_ipZ1Lba_1bybEvkmxft6WtVGvXE5FG-TKhqPwpAxmz1givpPPALHOYzzII9uVJ0fHCok7uqmHPxhpQ524MnLq0Wb4p_96dlKYM5s9QiKA?purpose=inline)

[medium.com](https://medium.com/%40shahbajcse/if-aws-networking-confuses-you-this-guide-is-your-missing-map-7da3dd55d1f5?utm_source=chatgpt.com)

### **Scenario 16. Private EC2 cannot download Linux packages**

**Root causes:** Missing NAT Gateway, incorrect private route table, DNS or outbound connectivity issue.

```bash
curl -Iv https://amazonlinux-2-repos-us-east-1.s3.dualstack.us-east-1.amazonaws.com
sudo dnf repolist
ip route
```

```bash
aws ec2 describe-route-tables \
  --filters Name=association.subnet-id,Values=subnet-xxxxxxxx

aws ec2 describe-nat-gateways \
  --filter Name=nat-gateway-id,Values=nat-xxxxxxxx
```

**Interview answer:** "I would check whether the private subnet has a route to a healthy NAT Gateway. I would also verify the NAT Gateway's public subnet route, Internet Gateway and DNS configuration."

### **Scenario 17. Two EC2 instances in the same VPC cannot communicate**

**Steps:** Check Security Groups, NACLs, local VPC route, destination service port and OS firewall.

```bash
nc -vz <destination-private-ip> 8080
sudo firewall-cmd --list-all
sudo ss -tulnp
```

```bash
aws ec2 describe-security-groups \
  --group-ids sg-xxxxxxxx sg-yyyyyyyy
```

**Interview answer:** "I would validate the communication path in both directions. I would check the destination service, Security Groups and stateless NACL rules."

### **Scenario 18. VPC peering connection is active but communication fails**

**Root causes:** Missing routes, overlapping CIDRs, incorrect Security Groups or DNS resolution configuration.

```bash
ip route
nc -vz <peer-private-ip> 22
```

```bash
aws ec2 describe-vpc-peering-connections
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Resolution:** Verify peering status, non-overlapping CIDRs, routes on both VPCs and security rules. Remember that VPC peering is not transitive.

### **Scenario 19. Site-to-Site VPN tunnel is down**

**Root causes:** Customer Gateway configuration changes, IPsec mismatch, network device failure, ISP issue.

```bash
ping <on-premises-private-ip>
traceroute <on-premises-private-ip>
```

```bash
aws ec2 describe-vpn-connections \
  --vpn-connection-ids vpn-xxxxxxxx
```

**Resolution:** Check tunnel status, VPN logs, customer gateway configuration and BGP/static routing. Coordinate with the on-premises network team.

### **Scenario 20. Direct Connect connectivity is unavailable**

Investigate:

- Physical circuit status.
- Virtual interface status.
- BGP session.
- VLAN and ASN configuration.
- Customer router changes.

```bash
aws directconnect describe-connections
aws directconnect describe-virtual-interfaces
```

**Interview answer:** "I would isolate whether the failure is physical connectivity, virtual interface configuration or BGP routing. I would coordinate with the carrier and network team and validate failover to VPN if configured."

### **Scenario 21. NACL blocks application traffic**

**Incident:** EC2 can receive requests but cannot return responses.

**Root cause:** NACL is stateless, and ephemeral ports may not be allowed.

```bash
nc -vz <destination-ip> 443
```

```bash
aws ec2 describe-network-acls \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Resolution:** Review numbered inbound and outbound NACL rules, allow only required application and ephemeral port ranges, and test both traffic directions.

### **Scenario 22. VPC Flow Logs show rejected traffic**

**Steps:**

1. Identify source and destination IP.
2. Check source/destination ports.
3. Inspect ACCEPT/REJECT records.
4. Identify the associated ENI.
5. Check Security Groups and NACLs.
6. Correct the required rule.

```bash
aws ec2 describe-network-interfaces \
  --filters Name=addresses.private-ip-address,Values=10.0.1.10

aws ec2 describe-flow-logs \
  --filter Name=resource-id,Values=vpc-xxxxxxxx
```

**Interview answer:** "I would use VPC Flow Logs to identify rejected network flows and determine whether the issue originates from Security Groups, NACLs or routing."

### **Scenario 23. VPC endpoint is not working**

**Root causes:** Endpoint policy, DNS settings, private DNS configuration, route table association or Security Group.

```bash
aws ec2 describe-vpc-endpoints \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx

aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

```bash
curl -Iv https://s3.ap-south-1.amazonaws.com
nslookup s3.ap-south-1.amazonaws.com
```

**Resolution:** Verify endpoint type, policy, route tables for gateway endpoints, endpoint Security Groups for interface endpoints, and DNS configuration.

### **Scenario 24. Application cannot connect to an external API**

**Root causes:** DNS failure, NAT issue, egress restriction, TLS problem or remote API outage.

```bash
nslookup api.example.com
curl -Iv https://api.example.com
openssl s_client -connect api.example.com:443 -servername api.example.com
```

```bash
aws ec2 describe-nat-gateways
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Interview answer:** "I would test DNS, TCP connectivity and TLS separately. This helps determine whether the failure is caused by DNS resolution, outbound networking, certificate validation or the external service."

### **Scenario 25. Network packet loss between application and database**

```bash
ping <database-private-ip>
mtr -rw <database-private-ip>
nc -vz <database-private-ip> 3306
```

```bash
aws ec2 describe-network-interfaces \
  --filters Name=addresses.private-ip-address,Values=10.0.2.10
```

**Resolution:** Correlate packet loss with network metrics, route changes, infrastructure events and database performance. Note that ICMP may be blocked even when TCP connectivity works.

### **Scenario 26. Cross-account VPC connectivity fails**

**Root causes:** Missing RAM sharing or peering/TGW configuration, missing routes, incorrect IAM role or account ownership restrictions.

```bash
aws ec2 describe-transit-gateway-attachments
aws ec2 describe-route-tables \
  --filters Name=vpc-id,Values=vpc-xxxxxxxx
```

**Resolution:** Validate cross-account resource sharing, attachment acceptance, Transit Gateway route tables, propagation and Security Groups.

### **Scenario 27. AWS network latency suddenly increases**

**Investigate:** CloudWatch network metrics, EC2 bandwidth limits, NAT Gateway metrics, Direct Connect/VPN, application latency and external dependencies.

```bash
ping <destination-ip>
mtr -rw <destination-ip>
ss -s
```

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/NATGateway \
  --metric-name ErrorPortAllocation \
  --dimensions Name=NatGatewayId,Value=nat-xxxxxxxx \
  --statistics Maximum \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

**Interview answer:** "I would compare application response time against network metrics and identify whether the latency is inside AWS, at the hybrid network boundary or in an external dependency."

## **Module 3: Load Balancer and Auto Scaling (28–37)**

[AWS Elastic Beanstalk vs ECS: Which is Better?](https://images.openai.com/static-rsc-4/uCVDa2El_0U2jJWYz6_MvS5kZdYUugaIY4K09mdRPzav4e7yWSmHIM0bT6vJQW-4kSLG9yoydEagAVcP_XLSH5iJCGWcJI37ahb9kq8eDMoMQBk9pbJf2pMrn2w8HPLYtTsxJ2rMpInp5XogN_Z19Hn5CwclEcwOfYKLhuqQlrY?purpose=inline)

[linkedin.com](https://www.linkedin.com/pulse/aws-elastic-beanstalk-vs-ecs-which-better-krishna-wattamwar?utm_source=chatgpt.com)

### **Scenario 28. ALB returns HTTP 502 Bad Gateway**

**Root causes:** Backend resets connection, invalid response, target application crash, TLS mismatch or target port issue.

```bash
curl -Iv http://localhost:8080
sudo systemctl status nginx
sudo journalctl -u nginx -n 100
```

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

aws elbv2 describe-load-balancers \
  --load-balancer-arns <load-balancer-arn>
```

**Interview answer:** "I would inspect ALB target health, backend service status, listener configuration and application logs. I would verify that the backend returns a valid response on the configured target port."

### **Scenario 29. ALB returns HTTP 504 Gateway Timeout**

**Root causes:** Slow backend response, application/database bottleneck, network connectivity or idle timeout.

```bash
curl -w 'time_total=%{time_total}\n' -o /dev/null -s http://localhost:8080
top
```

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Resolution:** Identify backend response time, investigate database and application performance, and review timeout settings. Do not simply increase timeout values without identifying the bottleneck.

### **Scenario 30. ALB returns HTTP 503 Service Unavailable**

**Root causes:** No healthy targets, no registered targets or listener forwarding configuration issue.

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

aws elbv2 describe-listeners \
  --load-balancer-arn <load-balancer-arn>
```

**Interview answer:** "I would inspect the target group and determine whether healthy targets are available. I would then investigate health check configuration, application status and target registration."

### **Scenario 31. ALB target group shows unhealthy instances**

**Steps:**

1. Check health check path.
2. Verify health check port and protocol.
3. Check application response.
4. Inspect target Security Group.
5. Check instance service logs.

```bash
curl -I http://localhost:8080/health
sudo ss -tulnp
```

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>
```

**Resolution:** Correct the health endpoint, target port, application availability or network permissions. Configure health checks that accurately reflect application readiness.

### **Scenario 32. HTTPS works but HTTP does not redirect**

**Root causes:** Missing HTTP listener, redirect rule misconfiguration or listener priority issue.

```bash
curl -I http://example.com
curl -Iv https://example.com
```

```bash
aws elbv2 describe-listeners \
  --load-balancer-arn <load-balancer-arn>
```

**Resolution:** Configure the HTTP listener with an approved redirect action to HTTPS.

### **Scenario 33. SSL certificate expired on ALB**

**Steps:** Check certificate expiration, identify certificate attached to listener, renew or replace the certificate and validate the certificate chain.

```bash
echo | openssl s_client \
  -connect example.com:443 \
  -servername example.com 2>/dev/null \
  | openssl x509 -noout -dates
```

```bash
aws acm describe-certificate \
  --certificate-arn <certificate-arn>

aws elbv2 describe-listeners \
  --load-balancer-arn <load-balancer-arn>
```

**Interview answer:** "I would inspect the certificate's validity and listener association. I would renew or replace the certificate through ACM and verify the complete HTTPS connection after deployment."

### **Scenario 34. Auto Scaling Group is not launching instances**

**Root causes:** EC2 quota, insufficient capacity, invalid launch template, subnet IP exhaustion, IAM or instance profile problems.

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name <asg-name>

aws autoscaling describe-auto-scaling-groups \
  --auto-scaling-group-names <asg-name>
```

**Resolution:** Read scaling activity failure messages, validate launch template, quotas, subnets and instance configuration.

### **Scenario 35. Auto Scaling launches instances but immediately terminates them**

**Root causes:** Health check failures, lifecycle hooks, scaling policy, instance warm-up or failed application startup.

```bash
aws autoscaling describe-scaling-activities \
  --auto-scaling-group-name <asg-name>

aws autoscaling describe-auto-scaling-instances
```

**Resolution:** Correlate termination reason, health checks and application startup logs. Correct the failure before increasing desired capacity.

### **Scenario 36. ALB traffic is distributed unevenly**

**Root causes:** Sticky sessions, uneven target health, long-running requests or differing target capacity.

```bash
aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

aws cloudwatch get-metric-statistics \
  --namespace AWS/ApplicationELB \
  --metric-name RequestCountPerTarget \
  --dimensions Name=LoadBalancer,Value=<load-balancer-dimension> \
  --statistics Average \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

**Resolution:** Compare target health, traffic metrics, session persistence and backend capacity.

### **Scenario 37. ALB is inaccessible from the internet**

**Root causes:** Internal ALB, missing IGW routes, incorrect subnet mapping, Security Group or DNS problem.

```bash
curl -Iv https://<alb-dns-name>
nslookup <alb-dns-name>
```

```bash
aws elbv2 describe-load-balancers \
  --load-balancer-arns <load-balancer-arn>
```

**Resolution:** Verify ALB scheme, subnet routing, Security Group, DNS resolution and listener configuration.

## **Module 4: RDS and database troubleshooting (38–47)**

[Migración de una base de datos MySQL en las instalaciones a Amazon RDS para MySQL - Recomendaciones de AWS](https://images.openai.com/static-rsc-4/riUhP8IujGZyYdTRLBLoR2yMaafyjy6Gtb8YB1lPJFRms1YLL2n3VDCQrfMWyTIt3nyZMsEqsSwyPMAbq2XnX4YVcwfHmCYomvO-ZjaTC5YiGkuQzh6U9DOpfKJUnKczjgwiHUwo1nGLfheGs7ZEIl88y10i0VwJY0oXZ8zS7c4?purpose=inline)

[docs.aws.amazon.com](https://docs.aws.amazon.com/es_es/prescriptive-guidance/latest/patterns/migrate-an-on-premises-mysql-database-to-amazon-rds-for-mysql.html?utm_source=chatgpt.com)

### **Scenario 38. Application cannot connect to RDS**

**Root causes:** Incorrect endpoint, port, Security Group, subnet group, DNS or database availability.

```bash
nslookup <rds-endpoint>
nc -vz <rds-endpoint> 3306
mysql -h <rds-endpoint> -u <username> -p
```

```bash
aws rds describe-db-instances \
  --db-instance-identifier <db-instance-id>
```

**Resolution:** Verify database status, endpoint, port, VPC connectivity, Security Groups and database credentials.

**Interview answer:** "I would test DNS and TCP connectivity first. If the port is reachable, I would investigate database authentication, user permissions and connection limits."

### **Scenario 39. RDS CPU utilization reaches 100%**

**Root causes:** Inefficient SQL queries, high concurrent traffic, missing indexes or database resource limitations.

```sql
SHOW FULL PROCESSLIST;
SHOW GLOBAL STATUS LIKE 'Threads_connected';
SHOW GLOBAL STATUS LIKE 'Slow_queries';
```

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name CPUUtilization \
  --dimensions Name=DBInstanceIdentifier,Value=<db-instance-id> \
  --statistics Average Maximum \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

**Resolution:** Identify expensive queries, inspect Performance Insights/Database Insights where available, optimize queries and indexes, and assess scaling needs.

### **Scenario 40. RDS connection limit exceeded**

**Root causes:** Application connection leaks, excessive concurrency, incorrect pooling or insufficient database capacity.

```sql
SHOW STATUS LIKE 'Threads_connected';
SHOW VARIABLES LIKE 'max_connections';
SHOW FULL PROCESSLIST;
```

**Resolution:** Identify connection owners, implement connection pooling, close unused sessions and optimize application connection management.

**Interview answer:** "I would inspect active connections and identify which application or service is creating excessive sessions. I would fix pooling or connection leaks rather than immediately increasing max_connections."

### **Scenario 41. RDS storage is full**

**Root causes:** Growing tables, transaction logs, binary logs, temporary data or insufficient allocated storage.

```sql
SELECT table_schema,
       SUM(data_length + index_length)/1024/1024 AS size_mb
FROM information_schema.tables
GROUP BY table_schema;
```

```bash
aws rds describe-db-instances \
  --db-instance-identifier <db-instance-id> \
  --query 'DBInstances[].{Allocated:AllocatedStorage,Free:MaxAllocatedStorage,Status:DBInstanceStatus}'
```

**Resolution:** Identify storage consumers, clean approved unnecessary data, configure storage autoscaling and plan storage expansion.

### **Scenario 42. RDS Multi-AZ failover occurred**

**Investigate:**

- RDS events.
- CloudWatch metrics.
- Database logs.
- Maintenance or infrastructure events.
- Application reconnection behavior.

```bash
aws rds describe-events \
  --source-type db-instance \
  --source-identifier <db-instance-id>

aws rds describe-db-instances \
  --db-instance-identifier <db-instance-id>
```

**Interview answer:** "I would inspect RDS events to understand the failover trigger. I would validate that applications reconnect using the database endpoint rather than a hardcoded IP and confirm database availability after failover."

### **Scenario 43. Database queries are running slowly**

```sql
SHOW FULL PROCESSLIST;
EXPLAIN SELECT * FROM employees WHERE employee_id = 100;
SHOW INDEX FROM employees;
```

**Resolution:** Review query plans, indexing, locks, database resource utilization and Performance Insights. Coordinate with the DBA or application team before changing production schemas.

### **Scenario 44. RDS is showing high read/write latency**

```bash
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS \
  --metric-name ReadLatency \
  --dimensions Name=DBInstanceIdentifier,Value=<db-instance-id> \
  --statistics Average Maximum \
  --period 300 \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

Also inspect WriteLatency, ReadIOPS, WriteIOPS, DiskQueueDepth and FreeableMemory.

**Resolution:** Determine whether the issue is query-related, storage-related or workload-related. Review storage configuration and database instance capacity.

### **Scenario 45. RDS password authentication fails**

**Root causes:** Wrong credentials, expired/rotated password, wrong database user, authentication plugin or secret mismatch.

```bash
mysql -h <rds-endpoint> -u <username> -p
```

```bash
aws secretsmanager get-secret-value \
  --secret-id <secret-name>
```

**Resolution:** Verify the approved secret source, rotate credentials securely if required and update dependent applications.

### **Scenario 46. RDS backup or snapshot failed**

```bash
aws rds describe-db-snapshots \
  --db-instance-identifier <db-instance-id>

aws rds describe-events \
  --source-type db-instance \
  --source-identifier <db-instance-id>
```

**Root causes:** KMS permissions, backup window conflicts, storage or configuration issues.

**Resolution:** Check backup status, events, retention configuration, encryption permissions and restore-test results.

### **Scenario 47. Application fails after RDS endpoint change**

**Root causes:** Hardcoded database endpoint, DNS cache, incorrect secrets, connection pool retaining old connections.

```bash
nslookup <rds-endpoint>
mysql -h <new-rds-endpoint> -u <username> -p
```

**Resolution:** Update configuration through the approved secret/configuration mechanism, refresh connection pools and validate the new endpoint.

## **Module 5: S3 and storage troubleshooting (48–55)**

[How to Use Bucket Policies and Apply Defense-in-Depth to Help Secure Your Amazon S3 Data | AWS Security Blog](https://images.openai.com/static-rsc-4/Wv_-4R1GWxBNqdgTXS8KRsXTR3FfCPLuXlnCs-moS9TeUOZ5LgM3dwFT2rCkmH4hz1yP9VslnH_3C0JYANrDaOElrpmq0bxL4hOTSFPmxQtWHEqPPgQkS4ojLjwI4t5ylCumXZoIpnszgK7KmAI68LOxPNJX9KEcK6S_eYUvuFw?purpose=inline)

[aws.amazon.com](https://aws.amazon.com/blogs/security/how-to-use-bucket-policies-and-apply-defense-in-depth-to-help-secure-your-amazon-s3-data/?utm_source=chatgpt.com)

### **Scenario 48. S3 AccessDenied error**

**Root causes:** Missing IAM permission, bucket policy deny, SCP, permission boundary, KMS restrictions.

```bash
aws sts get-caller-identity

aws s3api get-bucket-policy \
  --bucket <bucket-name>

aws s3api get-public-access-block \
  --bucket <bucket-name>
```

**Resolution:** Identify the caller identity and evaluate identity-based and resource-based policies, including explicit denies.

**Interview answer:** "I would identify the IAM principal making the request and inspect both identity and bucket policies. I would also verify SCPs, permission boundaries and KMS permissions before modifying access."

### **Scenario 49. EC2 cannot upload files to S3**

```bash
aws sts get-caller-identity
aws s3 cp test.txt s3://<bucket-name>/test.txt
```

```bash
aws iam get-instance-profile \
  --instance-profile-name <profile-name>
```

**Resolution:** Verify the EC2 instance profile, required `s3:PutObject` permission, bucket policy and encryption requirements. Prefer IAM roles over hardcoded credentials.

### **Scenario 50. S3 bucket accidentally becomes public**

```bash
aws s3api get-public-access-block \
  --bucket <bucket-name>

aws s3api get-bucket-policy-status \
  --bucket <bucket-name>
```

**Resolution:** Restrict public access, inspect bucket policy and ACL configuration, assess exposure and follow incident-response procedures.

### **Scenario 51. S3 cross-region replication is not working**

```bash
aws s3api get-bucket-replication \
  --bucket <source-bucket>

aws s3api get-bucket-versioning \
  --bucket <source-bucket>
```

**Root causes:** Versioning disabled, incorrect replication role, KMS permission issues or destination configuration.

**Resolution:** Verify replication configuration, source and destination versioning, IAM role, KMS permissions and replication metrics.

### **Scenario 52. S3 object upload fails with KMS error**

```bash
aws s3api head-object \
  --bucket <bucket-name> \
  --key <object-key>
```

```bash
aws kms describe-key \
  --key-id <kms-key-id>
```

**Resolution:** Verify key status, key policy and the caller's required KMS permissions, such as `kms:GenerateDataKey` and, where relevant, `kms:Decrypt`.

### **Scenario 53. S3 lifecycle policy is not deleting objects**

```bash
aws s3api get-bucket-lifecycle-configuration \
  --bucket <bucket-name>
```

**Resolution:** Verify lifecycle filters, object versions, noncurrent version expiration, retention settings and Object Lock. Remember that lifecycle processing is asynchronous.

### **Scenario 54. Application cannot download an S3 object**

```bash
aws s3api head-object \
  --bucket <bucket-name> \
  --key <object-key>

aws s3api get-object \
  --bucket <bucket-name> \
  --key <object-key> \
  /tmp/downloaded-file
```

**Resolution:** Verify object existence, IAM `s3:GetObject`, bucket policy, KMS decrypt permission and network path.

### **Scenario 55. EBS volume is not mounting**

```bash
lsblk
sudo blkid
df -h
sudo dmesg -T | tail -50
```

```bash
aws ec2 describe-volumes \
  --volume-ids vol-xxxxxxxx

aws ec2 describe-instances \
  --instance-ids i-xxxxxxxx
```

**Resolution:** Check volume attachment, device mapping, filesystem type, mount configuration and filesystem health. Do not format a volume that may contain existing production data.

## **Module 6: IAM and security troubleshooting (56–65)**

### **Scenario 56. AWS CLI returns AccessDenied**

```bash
aws sts get-caller-identity
aws configure list
```

```bash
aws iam simulate-principal-policy \
  --policy-source-arn <iam-user-or-role-arn> \
  --action-names s3:ListBucket \
  --resource-arns arn:aws:s3:::<bucket-name>
```

**Resolution:** Confirm identity, policy scope, explicit denies, SCPs, permissions boundaries and session policies.

### **Scenario 57. EC2 cannot assume IAM role**

```bash
aws sts get-caller-identity
aws sts get-caller-identity --query Arn
```

```bash
aws iam get-role \
  --role-name <role-name>

aws ec2 describe-iam-instance-profile-associations
```

**Resolution:** Validate role trust policy, EC2 instance profile association and role permissions.

### **Scenario 58. Cross-account role assumption fails**

```bash
aws sts assume-role \
  --role-arn arn:aws:iam::<account-id>:role/<role-name> \
  --role-session-name troubleshooting-session
```

**Resolution:** Check source identity permissions, target role trust policy, external ID if required, SCPs and session restrictions.

### **Scenario 59. Lambda cannot access DynamoDB**

```bash
aws lambda get-function-configuration \
  --function-name <function-name>

aws iam get-role \
  --role-name <lambda-role-name>
```

**Resolution:** Verify the Lambda execution role and required DynamoDB permissions, table ARN, region, resource policy where applicable and VPC networking if the function uses a VPC.

### **Scenario 60. IAM user has MFA but cannot access AWS Console**

**Root causes:** Incorrect MFA device, time drift, incorrect account sign-in, identity federation or policy restrictions.

```bash
aws iam list-mfa-devices \
  --user-name <username>

aws iam get-login-profile \
  --user-name <username>
```

**Resolution:** Validate the sign-in identity, MFA registration, federation flow and console permissions. Follow account recovery procedures.

### **Scenario 61. IAM access key is compromised**

**Steps:**

1. Treat as a security incident.
2. Identify the affected key.
3. Review CloudTrail activity.
4. Disable the key.
5. Rotate credentials.
6. Investigate resource changes and data exposure.
7. Remove hardcoded credentials.
8. Implement least privilege and monitoring.

```bash
aws iam list-access-keys \
  --user-name <username>

aws cloudtrail lookup-events \
  --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin
```

### **Scenario 62. KMS AccessDenied error**

```bash
aws kms describe-key \
  --key-id <key-id>

aws kms get-key-policy \
  --key-id <key-id> \
  --policy-name default
```

**Resolution:** Check key policy, IAM permissions, grants, key state, region and encryption context.

### **Scenario 63. AWS Secrets Manager secret retrieval fails**

```bash
aws secretsmanager describe-secret \
  --secret-id <secret-name>

aws secretsmanager get-secret-value \
  --secret-id <secret-name>
```

**Root causes:** IAM denial, KMS denial, secret rotation failure, wrong region or incorrect secret ARN.

**Resolution:** Validate execution role, secret resource policy, KMS key permissions and rotation configuration.

### **Scenario 64. GuardDuty identifies suspicious activity**

```bash
aws guardduty list-detectors

aws guardduty list-findings \
  --detector-id <detector-id>

aws guardduty get-findings \
  --detector-id <detector-id> \
  --finding-ids <finding-id>
```

**Resolution:** Validate finding details, affected identity and resources. Follow incident-response procedures, contain compromised credentials or resources and preserve investigation evidence.

### **Scenario 65. Security Hub reports critical misconfiguration**

```bash
aws securityhub get-findings \
  --filters '{"SeverityLabel":[{"Value":"CRITICAL","Comparison":"EQUALS"}]}'
```

**Resolution:** Validate finding status, affected resource, security standard and remediation guidance. Prioritize based on exposure and business impact.

## **Module 7: CloudWatch and monitoring (66–73)**

### **Scenario 66. CloudWatch alarm is not triggering**

```bash
aws cloudwatch describe-alarms \
  --alarm-names <alarm-name>

aws cloudwatch describe-alarm-history \
  --alarm-name <alarm-name> \
  --max-records 20
```

**Resolution:** Check metric dimensions, namespace, threshold, evaluation periods, missing data treatment and alarm state transitions.

### **Scenario 67. EC2 memory metric is missing**

```bash
sudo systemctl status amazon-cloudwatch-agent
sudo journalctl -u amazon-cloudwatch-agent -n 100
```

```bash
aws cloudwatch list-metrics \
  --namespace CWAgent
```

**Resolution:** Install/configure CloudWatch Agent, validate the JSON configuration, IAM permissions and connectivity.

### **Scenario 68. Application logs are not appearing in CloudWatch**

```bash
sudo systemctl status amazon-cloudwatch-agent
sudo tail -100 /opt/aws/amazon-cloudwatch-agent/logs/amazon-cloudwatch-agent.log
```

```bash
aws logs describe-log-groups
aws logs describe-log-streams \
  --log-group-name <log-group-name>
```

**Resolution:** Check log file paths, agent configuration, IAM `logs:PutLogEvents` permissions, region and network connectivity.

### **Scenario 69. CloudWatch notification is not reaching email**

```bash
aws sns list-topics
aws sns list-subscriptions-by-topic \
  --topic-arn <topic-arn>

aws cloudwatch describe-alarms \
  --alarm-names <alarm-name>
```

**Resolution:** Verify alarm action, SNS subscription confirmation, topic policy and delivery status.

### **Scenario 70. CloudWatch dashboard shows incorrect data**

**Root causes:** Wrong dimensions, incorrect period, metric aggregation, region mismatch or missing data.

```bash
aws cloudwatch list-metrics \
  --namespace AWS/EC2

aws cloudwatch get-metric-data \
  --metric-data-queries file://queries.json \
  --start-time 2026-12-26T00:00:00Z \
  --end-time 2026-12-27T00:00:00Z
```

**Resolution:** Validate namespace, metric name, dimensions, statistic, period and region.

### **Scenario 71. CloudTrail is not recording expected events**

```bash
aws cloudtrail describe-trails
aws cloudtrail get-trail-status \
  --name <trail-name>

aws cloudtrail lookup-events \
  --max-results 20
```

**Resolution:** Check trail configuration, management/data event selectors, multi-region settings, delivery status and S3 permissions.

### **Scenario 72. High CloudWatch Logs ingestion costs**

```bash
aws logs describe-log-groups \
  --query 'logGroups[].{Name:logGroupName,StoredBytes:storedBytes,Retention:retentionInDays}'
```

**Resolution:** Identify high-volume log groups, reduce unnecessary debug logging, apply suitable retention, filter events and review ingestion requirements.

### **Scenario 73. Monitoring does not detect application downtime**

**Resolution:** Implement multiple monitoring layers:

- EC2 system and instance status checks.
- Application health endpoint.
- ALB target health.
- Synthetic availability checks.
- CloudWatch alarms.
- SNS notifications and incident escalation.

**Interview answer:** "I would avoid relying only on CPU and memory metrics. I would add application-level health monitoring so that infrastructure availability and actual user experience are both monitored."

## **Module 8: Route 53, DNS and SSL (74–80)**

### **Scenario 74. Website domain is not resolving**

```bash
dig example.com
nslookup example.com
dig NS example.com
```

```bash
aws route53 list-hosted-zones
aws route53 list-resource-record-sets \
  --hosted-zone-id <hosted-zone-id>
```

**Resolution:** Check domain registration nameservers, hosted zone, DNS records, TTL and resolver configuration.

### **Scenario 75. DNS resolves to an incorrect IP**

```bash
dig example.com A
dig example.com CNAME
```

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id <hosted-zone-id>
```

**Resolution:** Verify the record value, routing policy, alias target, health check and DNS caching.

### **Scenario 76. Route 53 failover routing is not working**

```bash
aws route53 list-resource-record-sets \
  --hosted-zone-id <hosted-zone-id>

aws route53 list-health-checks
```

**Resolution:** Validate primary and secondary records, health check configuration, failover policy and DNS TTL.

### **Scenario 77. Private hosted zone cannot resolve internal DNS**

```bash
dig internal.example.local
cat /etc/resolv.conf
```

```bash
aws route53 list-hosted-zones-by-vpc \
  --vpc-id vpc-xxxxxxxx \
  --vpc-region ap-south-1
```

**Resolution:** Check VPC association, DNS support, DNS hostnames and resolver configuration.

### **Scenario 78. SSL certificate mismatch**

```bash
openssl s_client \
  -connect example.com:443 \
  -servername example.com
```

```bash
aws acm describe-certificate \
  --certificate-arn <certificate-arn>
```

**Resolution:** Validate domain names, SAN entries, certificate chain, listener attachment and certificate selection.

### **Scenario 79. SSL certificate renewal failed**

```bash
aws acm describe-certificate \
  --certificate-arn <certificate-arn>
```

**Resolution:** Inspect ACM validation status, DNS validation records, domain ownership and certificate renewal events.

### **Scenario 80. Website works from one network but not another**

**Root causes:** DNS caching, ISP DNS, corporate proxy, firewall, geographic routing or split-horizon DNS.

```bash
dig example.com
curl -Iv https://example.com
traceroute example.com
```

**Resolution:** Compare DNS answers, routing, proxy behavior and TLS connectivity from both networks.

## **Module 9: EKS, Docker and Kubernetes (81–90)**

[5 Ways to Run Your Containerized App on AWS in 2026](https://images.openai.com/static-rsc-4/OVbyrmiPIwvXeL7JJmqwGR8sCBUzRkg0AE7ccVKGGa3Lf_B7RZ79XSBNoLizMqXNLY2RPXemBABqyP2dP_1EX1nJusjmRDdpZCp3BWx854P0WpjJysg4Xy3uWqcZY7x5lPD-rU5EVKNxsJMXqI4nu_RvKHQuVU-efpnGaFcmVNU?purpose=inline)

[cloudqubes.com](https://cloudqubes.com/blog/5-ways-to-run-your-containerized-app-on-aws-in-2026?utm_source=chatgpt.com)

### **Scenario 81. Kubernetes pod stuck in Pending**

```bash
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl get nodes
kubectl get events -A --sort-by=.lastTimestamp
```

```bash
aws eks describe-cluster \
  --name <cluster-name> \
  --region ap-south-1
```

**Root causes:** Insufficient CPU/memory, node selector mismatch, taints, PVC or scheduling constraints.

**Interview answer:** "I would inspect pod events and scheduler messages. I would determine whether the issue is resource capacity, node scheduling constraints or storage provisioning."

### **Scenario 82. Pod is in CrashLoopBackOff**

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get pod <pod-name> -o yaml
```

**Root causes:** Application crash, invalid configuration, missing secrets, failed health probes or insufficient resources.

**Resolution:** Inspect previous container logs, events, environment variables, probes and resource limits.

### **Scenario 83. ImagePullBackOff in EKS**

```bash
kubectl describe pod <pod-name>
kubectl get pods -A
```

```bash
aws ecr describe-images \
  --repository-name <repository-name> \
  --region ap-south-1
```

**Root causes:** Wrong image tag, missing repository, ECR authentication or IAM permission issues.

**Resolution:** Validate image URI, tag, ECR access, node/pod identity configuration and repository availability.

### **Scenario 84. Kubernetes worker node shows NotReady**

```bash
kubectl describe node <node-name>
kubectl get nodes -o wide
kubectl get events -A
```

```bash
aws eks describe-nodegroup \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name>
```

**Root causes:** Kubelet failure, node resource exhaustion, CNI issue or connectivity problem.

**Resolution:** Investigate node health, kubelet, networking and EC2 instance status. Drain or replace nodes only using an approved workload-safe procedure.

### **Scenario 85. Kubernetes Service is not accessible**

```bash
kubectl get svc
kubectl get endpoints <service-name>
kubectl describe svc <service-name>
kubectl get pods --show-labels
```

**Root causes:** Incorrect selectors, target port mismatch, pod readiness or network policy.

**Resolution:** Validate service selectors, endpoints, port mappings and pod health.

### **Scenario 86. EKS application is not accessible through Ingress**

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name>
kubectl get pods -n kube-system
```

```bash
aws elbv2 describe-load-balancers
aws elbv2 describe-target-groups
```

**Root causes:** AWS Load Balancer Controller issue, incorrect annotations, missing permissions or target group health.

**Resolution:** Inspect controller logs, IAM permissions, ingress rules, ALB configuration and target health.

### **Scenario 87. EKS pods cannot access RDS**

```bash
kubectl exec -it <pod-name> -- sh
nslookup <rds-endpoint>
nc -vz <rds-endpoint> 3306
```

**Resolution:** Check pod-to-VPC connectivity, Security Groups for Pods where applicable, node Security Groups, RDS Security Groups, routing and credentials.

### **Scenario 88. Docker container exits immediately**

```bash
docker ps -a
docker logs <container-id>
docker inspect <container-id>
docker events --since 1h
```

**Root causes:** Main process exits, invalid command, missing environment variables, application failure.

**Resolution:** Inspect container logs, entrypoint, environment and exit code.

### **Scenario 89. Docker container cannot communicate with another container**

```bash
docker network ls
docker network inspect <network-name>
docker inspect <container-id>
docker exec -it <container-id> sh
```

**Resolution:** Verify network membership, container DNS, exposed/listening ports and application bind address.

### **Scenario 90. EKS deployment is successful but application version does not update**

```bash
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl describe deployment <deployment-name>
kubectl get pods -o wide
```

**Root causes:** Reused image tag, incorrect image pull policy, stale manifest or rollout configuration.

**Resolution:** Use immutable image tags or digests, verify the deployed image and confirm rollout completion.

## **Module 10: CI/CD, backups, DR and cost (91–100)**

### **Scenario 91. Jenkins pipeline fails during deployment**

**Steps:**

1. Identify failed pipeline stage.
2. Inspect console logs.
3. Validate credentials.
4. Check build artifacts.
5. Verify deployment connectivity.
6. Check target infrastructure.
7. Re-run only after identifying the failure.

```bash
systemctl status jenkins
journalctl -u jenkins -n 100
```

```bash
aws sts get-caller-identity
aws ec2 describe-instances \
  --filters Name=tag:Environment,Values=production
```

**Interview answer:** "I would isolate whether the failure is in source checkout, build, testing, artifact publishing or deployment. I would check credentials and logs, then validate the deployed version."

### **Scenario 92. CodePipeline deployment fails**

```bash
aws codepipeline get-pipeline-state \
  --name <pipeline-name>

aws codepipeline list-pipeline-executions \
  --pipeline-name <pipeline-name>
```

**Root causes:** IAM permission, artifact access, CodeBuild failure, deployment configuration or approval gate.

**Resolution:** Identify the failed action and stage, inspect logs, validate artifact storage and role permissions.

### **Scenario 93. Terraform deployment fails in production**

```bash
terraform init
terraform validate
terraform plan
terraform state list
terraform state show <resource-address>
```

```bash
aws sts get-caller-identity
aws ec2 describe-vpcs
```

**Root causes:** State lock, provider mismatch, permissions, resource conflicts, invalid configuration or drift.

**Interview answer:** "I would inspect the Terraform error and plan before making changes. I would check state consistency, provider versions, permissions and resource drift. I would never manually delete state files to resolve a production deployment failure."

### **Scenario 94. AWS backup job failed**

```bash
aws backup list-backup-jobs \
  --by-state FAILED

aws backup list-protected-resources
aws backup list-backup-vaults
```

**Root causes:** IAM permissions, resource configuration, KMS permissions, backup vault or service-specific limitations.

**Resolution:** Inspect failure messages, validate backup plans and permissions, then run a controlled backup test.

### **Scenario 95. Application data is accidentally deleted**

**Response:**

1. Declare and classify the incident.
2. Stop further destructive activity.
3. Identify the affected data.
4. Check S3 versioning, EBS snapshots, RDS backups or AWS Backup recovery points.
5. Select a recovery point.
6. Restore into a safe location.
7. Validate data integrity.
8. Plan production cutover.

```bash
aws s3api list-object-versions \
  --bucket <bucket-name>

aws rds describe-db-snapshots \
  --db-instance-identifier <db-instance-id>

aws ec2 describe-snapshots \
  --owner-ids self
```

**Interview answer:** "I would identify the data source and available recovery points. I would restore into a separate environment, validate the data with the application team and perform a controlled recovery."

### **Scenario 96. Disaster recovery region is not available for failover**

**Root causes:** Incomplete replication, missing infrastructure, outdated AMIs, unavailable secrets, DNS issues or insufficient capacity.

```bash
aws ec2 describe-instances \
  --region <dr-region>

aws rds describe-db-instances \
  --region <dr-region>

aws s3api get-bucket-replication \
  --bucket <source-bucket>
```

**Resolution:** Validate replication, infrastructure readiness, credentials, network connectivity and documented RTO/RPO. Conduct regular DR drills.

### **Scenario 97. AWS bill suddenly increases**

**Steps:**

1. Open Cost Explorer.
2. Identify the service with increased cost.
3. Group costs by service, region and usage type.
4. Identify newly provisioned resources.
5. Review CloudTrail.
6. Implement approved cost optimization.

```bash
aws ce get-cost-and-usage \
  --time-period Start=2026-12-01,End=2027-01-01 \
  --granularity MONTHLY \
  --metrics UnblendedCost \
  --group-by Type=DIMENSION,Key=SERVICE
```

**Interview answer:** "I would identify the service responsible using Cost Explorer and then investigate usage types and resource-level costs. I would look for idle EC2 instances, oversized resources, NAT Gateway data processing, EBS volumes and unnecessary data transfer."

### **Scenario 98. EBS snapshot cost is increasing**

```bash
aws ec2 describe-snapshots \
  --owner-ids self \
  --query 'Snapshots[].{ID:SnapshotId,Volume:VolumeId,Start:StartTime,Size:VolumeSize}'
```

**Resolution:** Review snapshot lifecycle, retention policies, backup requirements and dependencies. Delete only snapshots confirmed unnecessary under the retention policy.

### **Scenario 99. Production deployment causes application downtime**

**Root causes:** Failed deployment, incompatible database schema, missing configuration, incorrect image or failed health checks.

```bash
kubectl rollout history deployment/<deployment-name>
kubectl rollout status deployment/<deployment-name>
kubectl describe deployment <deployment-name>
```

**Resolution:** Assess impact, stop further deployment, perform approved rollback, validate application health and preserve deployment logs for RCA.

**Interview answer:** "I would prioritize service restoration. I would assess whether rollback is safe, execute the approved rollback procedure and verify application functionality. Afterwards, I would investigate why the deployment passed CI/CD but failed in production."

### **Scenario 100. Major production outage affecting multiple AWS services**

Critical incident / L3 scenario

**Incident:** Production application is unavailable. EC2, ALB and RDS show abnormal metrics.

**Step-by-step approach:**

1. Declare a major incident and identify the incident commander.
2. Establish business impact and affected regions.
3. Check AWS Health and service events.
4. Inspect ALB target health and error rates.
5. Check EC2 status, CPU, memory and network.
6. Check RDS availability, connections and latency.
7. Inspect recent deployments and infrastructure changes.
8. Check DNS, routing and Security Groups.
9. Identify the primary failure and dependencies.
10. Execute the approved recovery or failover plan.
11. Validate end-to-end application functionality.
12. Publish incident updates and prepare RCA.

**Useful commands:**

```bash
aws health describe-events

aws ec2 describe-instance-status \
  --include-all-instances

aws elbv2 describe-target-health \
  --target-group-arn <target-group-arn>

aws rds describe-db-instances

aws cloudwatch describe-alarms \
  --state-value ALARM

aws cloudtrail lookup-events \
  --max-results 50
```

**Interview answer:**

"In a major production outage, my first priority is restoring business-critical services while maintaining communication with stakeholders. I would divide the investigation into infrastructure, networking, database and application layers. I would correlate monitoring metrics with recent changes and AWS service events to isolate the root cause. Once the service is restored, I would validate end-to-end functionality, document the incident timeline and prepare an RCA with corrective and preventive actions."

# **Part B – Essential Linux troubleshooting command reference**

For an 8-year experience interview, you should be able to explain what each command checks and when you use it.

## **3. Linux commands used in production support**

| Category     | Commands                                | Purpose                    |
| ------------ | --------------------------------------- | -------------------------- |
| CPU          | `top`, `htop`, `uptime`                 | CPU and load               |
| Memory       | `free -h`, `vmstat`                     | Memory and swap            |
| Disk         | `df -h`, `du -sh`, `lsblk`              | Disk utilization           |
| Processes    | `ps aux`, `kill`, `pgrep`               | Process management         |
| Services     | `systemctl status`, `systemctl restart` | Service troubleshooting    |
| Logs         | `journalctl`, `tail`, `grep`            | Log analysis               |
| Network      | `ss`, `netstat`, `ip route`             | Network troubleshooting    |
| DNS          | `dig`, `nslookup`, `getent`             | DNS resolution             |
| Connectivity | `curl`, `nc`, `traceroute`              | Connectivity testing       |
| Storage      | `mount`, `lsblk`, `blkid`               | Filesystem troubleshooting |
| Security     | `chmod`, `chown`, `sudo`                | Permissions                |
| Kernel       | `dmesg`, `journalctl -k`                | Kernel-level issues        |

### **Five commands you should know particularly well**

```bash
# 1. Identify high CPU processes
ps aux --sort=-%cpu | head

# 2. Identify high memory processes
ps aux --sort=-%mem | head

# 3. Check disk usage
df -h

# 4. Identify listening ports
sudo ss -tulnp

# 5. Investigate application errors
sudo journalctl -u nginx -n 100
```

# **Part C – Essential AWS CLI reference**

## **4. AWS CLI commands for production troubleshooting**

| AWS service     | Command                                        |
| --------------- | ---------------------------------------------- |
| Identity        | `aws sts get-caller-identity`                  |
| EC2             | `aws ec2 describe-instances`                   |
| EC2 health      | `aws ec2 describe-instance-status`             |
| Security Groups | `aws ec2 describe-security-groups`             |
| VPC             | `aws ec2 describe-vpcs`                        |
| Subnets         | `aws ec2 describe-subnets`                     |
| Route tables    | `aws ec2 describe-route-tables`                |
| NAT Gateway     | `aws ec2 describe-nat-gateways`                |
| ALB             | `aws elbv2 describe-load-balancers`            |
| Target groups   | `aws elbv2 describe-target-health`             |
| Auto Scaling    | `aws autoscaling describe-auto-scaling-groups` |
| RDS             | `aws rds describe-db-instances`                |
| S3              | `aws s3api list-buckets`                       |
| IAM             | `aws iam list-roles`                           |
| CloudWatch      | `aws cloudwatch describe-alarms`               |
| CloudTrail      | `aws cloudtrail lookup-events`                 |
| Route 53        | `aws route53 list-hosted-zones`                |
| EKS             | `aws eks list-clusters`                        |
| ECR             | `aws ecr describe-repositories`                |
| Backup          | `aws backup list-backup-jobs`                  |

**Important:** Replace placeholders with actual resource IDs and use the correct AWS region, account and profile. Some commands require additional IAM permissions.

# **Part D – Senior-level interview questions**

## **5. Top 20 questions for an 8-year AWS Cloud Support Engineer**

These questions test your troubleshooting methodology rather than simple definitions.

| #  | Interview question                                        | What the interviewer expects           |
| -- | --------------------------------------------------------- | -------------------------------------- |
| 1  | How do you handle a P1 production incident?               | Incident management and prioritization |
| 2  | How do you troubleshoot an EC2 outage?                    | Infrastructure and OS troubleshooting  |
| 3  | How do you troubleshoot intermittent connectivity?        | Network investigation                  |
| 4  | How do you identify the root cause of 504 errors?         | ALB and application analysis           |
| 5  | How do you handle RDS connection exhaustion?              | Database troubleshooting               |
| 6  | How do you troubleshoot AccessDenied?                     | IAM policy evaluation                  |
| 7  | How do you troubleshoot high CPU?                         | Linux and CloudWatch                   |
| 8  | How do you handle disk space exhaustion?                  | Linux and EBS                          |
| 9  | How do you investigate unexpected reboots?                | CloudTrail and OS logs                 |
| 10 | How do you troubleshoot private subnet connectivity?      | NAT and routing                        |
| 11 | How do you investigate S3 replication failures?           | Storage and IAM                        |
| 12 | How do you troubleshoot EKS CrashLoopBackOff?             | Kubernetes                             |
| 13 | How do you manage SSL certificate failures?               | ACM and TLS                            |
| 14 | How do you investigate AWS billing spikes?                | Cost Explorer                          |
| 15 | How do you perform disaster recovery?                     | RTO and RPO                            |
| 16 | How do you troubleshoot failed CI/CD pipelines?           | Jenkins and deployment                 |
| 17 | How do you investigate security incidents?                | GuardDuty and CloudTrail               |
| 18 | How do you prevent recurring incidents?                   | RCA and automation                     |
| 19 | How do you manage changes in production?                  | Change management                      |
| 20 | How do you coordinate with application and network teams? | Communication and ownership            |

## **6. Interview-ready answer framework**

Use the following framework when answering scenario-based questions.

**Example: Production website is down.**

**Interviewer:** Your production website is suddenly unavailable. How would you troubleshoot it?

**Answer:**

First, I would understand the business impact and confirm whether the issue affects all users or only specific users.

I would follow a layered troubleshooting approach:

1. **Infrastructure:** Check EC2 instance health, status checks and CloudWatch metrics.
2. **Load Balancer:** Verify ALB health checks, target registration and HTTP error codes.
3. **Networking:** Check Security Groups, NACLs, route tables and DNS resolution.
4. **Application:** Verify Nginx/Apache, application processes and application logs.
5. **Database:** Check RDS availability, connections, CPU and database latency.
6. **Recent changes:** Review CloudTrail and recent deployments for configuration changes.

After identifying the root cause, I would implement the safest corrective action and validate application availability from the user's perspective.

Finally, I would document the incident, prepare an RCA and recommend preventive measures such as improved monitoring, health checks and automated recovery.

## **7. RCA – Root Cause Analysis template**

Senior cloud support engineers are often expected to prepare an RCA after major incidents.

# Production Incident – Root Cause Analysis

**Incident ID:** INC-XXXX

**Application:** Production Application

**AWS Environment:** Production

**Severity:** P1 / P2 / P3

**Incident Start Time:** [Date and Time]

**Incident Resolution Time:** [Date and Time]

### 1. Incident Summary

Describe what happened and which application or AWS services were affected.

### 2. Business Impact

- Users affected:
- Application availability:
- Services affected:
- Business impact:

### 3. Root Cause

Explain the technical reason behind the incident.

### 4. Troubleshooting Performed

- CloudWatch metrics reviewed.
- EC2 status checks verified.
- Security Groups and network connectivity checked.
- Application logs reviewed.
- Database connectivity verified.
- Recent changes investigated.

### 5. Resolution

Explain the corrective action taken to restore the service.

### 6. Validation

Confirm application availability, infrastructure health and successful end-to-end testing.

### 7. Preventive Actions

- Configure CloudWatch alarms.
- Improve application health checks.
- Automate recovery where appropriate.
- Review capacity and performance.
- Improve deployment validation.

### 8. Lessons Learned

Document what can be improved in incident detection, communication and resolution.

# **Part E – Practical preparation roadmap**

## **8. 30-day AWS troubleshooting study plan**

This roadmap will help you turn the 100 scenarios into practical interview preparation.

## **30-day learning schedule**

1. **Days 1–5: EC2 and Linux**
   - EC2 status checks
   - CPU, memory and disk
   - SSH troubleshooting
   - Nginx and Apache
   - Linux logs and services
2. **Days 6–9: VPC and Networking**
   - Public and private subnets
   - NAT and Internet Gateway
   - Security Groups and NACLs
   - VPC peering and VPN
3. **Days 10–13: ALB, Auto Scaling and RDS**
   - 502, 503 and 504 errors
   - Target group health
   - Auto Scaling failures
   - Database connectivity and performance
4. **Days 14–17: S3, IAM and Security**
   - AccessDenied troubleshooting
   - IAM roles and policies
   - KMS
   - S3 replication and encryption
5. **Days 18–21: Monitoring and DNS**
   - CloudWatch Agent
   - CloudWatch alarms
   - CloudTrail
   - Route 53 and SSL
6. **Days 22–25: EKS and DevOps**
   - Kubernetes pod failures
   - ECR and EKS
   - Docker troubleshooting
   - Jenkins and Terraform
7. **Days 26–30: Production incidents and interviews**
   - Backup and disaster recovery
   - AWS cost optimization
   - Major incident management
   - RCA preparation
   - Mock interviews

## **9. Hands-on labs to perform in your AWS environment**

Since you already have experience with Terraform, EC2, RDS, Docker, Kubernetes and AWS CLI, use practical failure simulations rather than only reading interview answers.

| Lab | Practical exercise                                    | Expected learning           |
| --- | ----------------------------------------------------- | --------------------------- |
| 1   | Stop Nginx on EC2                                     | Application troubleshooting |
| 2   | Introduce a controlled Security Group restriction     | Network troubleshooting     |
| 3   | Fill a disposable test filesystem                     | Disk troubleshooting        |
| 4   | Configure an incorrect ALB health-check path          | Target health               |
| 5   | Remove an approved test IAM permission                | AccessDenied                |
| 6   | Use an incorrect RDS test credential                  | Database authentication     |
| 7   | Deploy a pod with an invalid image tag                | ImagePullBackOff            |
| 8   | Deploy an application with an invalid startup command | CrashLoopBackOff            |
| 9   | Misconfigure a test CloudWatch alarm                  | Monitoring                  |
| 10  | Deploy and roll back a test application               | CI/CD                       |

Lab safety

Use disposable development resources, not your production environment. Restore all changes after testing, and check AWS costs before leaving resources running.

# **Part F – Interview readiness checklist**

## **10. Skills to demonstrate confidently**

**Preparation progress**

# **0%**

0 of 23 skills completed

**AWS Infrastructure**

EC2 lifecycle and status checks

EBS volumes and snapshots

VPC, subnets and routing

Security Groups and NACLs

ALB and Auto Scaling

RDS and S3

**Linux and Networking**

CPU, memory and disk analysis

systemd and service troubleshooting

Linux logs and permissions

DNS and TCP/IP

SSH and connectivity troubleshooting

Nginx and Apache

**AWS Security and Monitoring**

IAM policies and roles

KMS and Secrets Manager

CloudWatch and CloudTrail

GuardDuty and Security Hub

AWS Backup and disaster recovery

**DevOps and Operations**

Docker and EKS troubleshooting

Jenkins and CI/CD

Terraform troubleshooting

Incident management and RCA

Change management and SLA

Cost optimization

Reset checklist

## **11. Important technical interview advice**

For an 8-year experience interview, knowing 100 AWS commands is not enough.

You should demonstrate these five capabilities:

1. **Technical depth:** Explain how AWS services communicate with each other.
2. **Troubleshooting ownership:** Explain how you personally investigate and resolve incidents.
3. **Production discipline:** Understand severity, impact, change approval and rollback.
4. **Root cause analysis:** Explain why an issue happened and how you prevent recurrence.
5. **Communication:** Explain technical issues in a way that application teams and management understand.

**One important point about experience:** If your experience is primarily in technical support, infrastructure support and DevOps support, present those responsibilities accurately. You can demonstrate senior-level troubleshooting knowledge without claiming eight years of hands-on AWS administration.

## **12. Recommended next step: Practical interview simulation**

I recommend practising these scenarios as a live technical interview rather than memorizing the answers.

We can use the following format:

- Interviewer gives you a production incident.
- You explain your investigation.
- You select Linux and AWS CLI commands.
- You identify the root cause.
- You propose the resolution.
- I evaluate your response at an experienced L2/L3 support-engineer level.

Start with this question:

**Production Incident #1**

Your company hosts a customer-facing application on AWS:

- EC2 instance: Running.
- ALB: Active.
- RDS MySQL: Available.
- CloudWatch: EC2 CPU utilization is normal.
- Users report that the application is returning HTTP 504 errors.

**As the AWS Cloud Support Engineer, what are the first five troubleshooting steps you would perform?**

This is the kind of scenario you should be able to handle confidently in an 8-year experience interview.
