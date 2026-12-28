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
