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
