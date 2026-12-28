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
