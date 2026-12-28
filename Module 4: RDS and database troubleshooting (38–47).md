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
