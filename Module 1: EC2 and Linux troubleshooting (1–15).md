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
