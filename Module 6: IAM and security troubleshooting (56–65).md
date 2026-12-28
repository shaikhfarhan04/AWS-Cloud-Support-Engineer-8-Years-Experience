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
