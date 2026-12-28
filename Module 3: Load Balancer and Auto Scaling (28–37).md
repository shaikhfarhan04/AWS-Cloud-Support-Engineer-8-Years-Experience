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
