# **AWS Cloud Troubleshooting Scenarios – 8 Years Experience**

For an **AWS Cloud Support Engineer / AWS Cloud Operations Engineer / DevOps Support Engineer with 8 years of experience**, you should be comfortable troubleshooting production-level AWS infrastructure, networking, security, compute, storage, databases, monitoring, and CI/CD issues.

Below are practical, real-world scenarios commonly encountered in enterprise AWS environments.

## **1. AWS EC2 Troubleshooting**

Production scenarios

| Scenario                                    | Troubleshooting approach                                                     |
| ------------------------------------------- | ---------------------------------------------------------------------------- |
| EC2 instance unreachable                    | Check instance status checks, Security Groups, NACL, route table and SSH/RDP |
| EC2 CPU utilization 100%                    | Check CloudWatch, `top`, `htop`, process utilization and application logs    |
| EC2 instance is running but website is down | Check Nginx/Apache, application service, port listening and OS firewall      |
| EC2 disk space is full                      | Run `df -h`, `du -sh`, inspect logs and extend EBS volume                    |
| EC2 suddenly rebooted                       | Check CloudTrail, system logs, CloudWatch metrics and scheduled events       |
| EC2 SSH connection timeout                  | Check public IP, Internet Gateway, route table and inbound port 22           |
| EC2 status check failed                     | Investigate system status versus instance status checks                      |

**Important Linux commands:**

```bash
top
free -m
df -h
lsblk
uptime
systemctl status nginx
journalctl -xe
ss -tulnp
dmesg
```

## **2. AWS VPC and Networking**

Advanced troubleshooting

| Scenario                              | Root cause to investigate                                       |
| ------------------------------------- | --------------------------------------------------------------- |
| EC2 cannot access the internet        | NAT Gateway, Internet Gateway, route table                      |
| Private EC2 cannot download packages  | NAT Gateway or VPC endpoints                                    |
| Two EC2 instances cannot communicate  | Security Groups, NACL, routing                                  |
| Application Load Balancer returns 502 | Backend application, target port, health checks                 |
| ALB returns 504 Gateway Timeout       | Backend response timeout, connectivity, application performance |
| VPN connectivity is down              | Customer Gateway, Virtual Private Gateway, tunnel status        |
| DNS resolution fails                  | Route 53 records, Resolver, DNS settings                        |
| Cross-VPC communication fails         | VPC peering, routes, CIDR overlap, security rules               |

**Useful commands:**

```bash
ping <private-ip>
curl -I http://<application-ip>
telnet <private-ip> 3306
nslookup example.com
traceroute <destination>
ip route
```

## **3. AWS RDS and Database Troubleshooting**

| Scenario                              | Troubleshooting                                |
| ------------------------------------- | ---------------------------------------------- |
| Application cannot connect to RDS     | SG, port 3306/5432, subnet groups              |
| Too many database connections         | Check connection count and application pooling |
| RDS CPU utilization high              | Performance Insights and slow queries          |
| Database storage full                 | FreeStorageSpace, storage autoscaling          |
| RDS failover occurred                 | Multi-AZ events and CloudWatch                 |
| Database connection timeout           | Network ACL, SG, DNS and routing               |
| Application experiencing slow queries | Query execution plans, indexes and locks       |

## **4. AWS S3 Troubleshooting**

| Scenario                        | Troubleshooting                                              |
| ------------------------------- | ------------------------------------------------------------ |
| Access Denied                   | IAM policies, bucket policy, SCP, ACL                        |
| Application cannot upload files | IAM permissions and KMS permissions                          |
| S3 bucket accidentally exposed  | Block Public Access and bucket policy                        |
| S3 replication not working      | Replication IAM role, versioning and destination permissions |
| Objects cannot be decrypted     | KMS key permissions                                          |
| Application receives 403 errors | Verify identity policy, bucket policy and encryption         |

## **5. AWS IAM and Security Troubleshooting**

Real-world examples:

- EC2 instance cannot access S3.
- IAM user cannot assume a role.
- Cross-account access denied.
- Lambda cannot access DynamoDB.
- EKS pods cannot access AWS services.
- AWS CLI returns `AccessDenied`.
- IAM policy appears correct but access is still denied.

Investigate:

- IAM identity policies.
- Resource-based policies.
- Trust relationships.
- Permission boundaries.
- AWS Organizations SCPs.
- STS temporary credentials.
- KMS key policies.

## **6. AWS CloudWatch and Monitoring**

| Scenario                           | Troubleshooting                                       |
| ---------------------------------- | ----------------------------------------------------- |
| CloudWatch alarm not triggering    | Alarm thresholds, missing data and evaluation periods |
| EC2 memory utilization unavailable | CloudWatch Agent configuration                        |
| Application logs missing           | Log group, IAM permissions, agent configuration       |
| CPU alarm triggered repeatedly     | Workload analysis and scaling policies                |
| No monitoring metrics              | Agent status, IAM role and network connectivity       |

## **7. AWS Load Balancer and Auto Scaling**

- ALB target group showing unhealthy targets.
- Application returning HTTP 503.
- Auto Scaling Group not launching instances.
- Instances repeatedly terminating.
- Health checks failing.
- Traffic not distributed evenly.
- SSL certificate expired.
- HTTPS working but HTTP failing.

## **8. AWS EKS and DevOps Troubleshooting**

| Scenario               | Troubleshooting                                     |
| ---------------------- | --------------------------------------------------- |
| Pod stuck in Pending   | CPU/memory, node capacity, PVC                      |
| ImagePullBackOff       | ECR permissions, image name and tag                 |
| CrashLoopBackOff       | Application logs, environment variables             |
| Worker node NotReady   | Kubelet, networking, node resources                 |
| Service unavailable    | Service selector, endpoints and ports               |
| Ingress not accessible | ALB Controller, Ingress rules and target groups     |
| Deployment failed      | Kubernetes events, manifests and image availability |

Useful commands:

```bash
kubectl get nodes
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get svc
kubectl get events -A
kubectl describe node <node-name>
```

## **9. Real-world production incident interview questions**

These are particularly important for an 8-year AWS Cloud Support profile.

1. Your production website suddenly becomes unavailable. How will you troubleshoot it?
2. EC2 is running, but SSH is not working. What will you check?
3. Application Load Balancer returns 504 errors. How will you identify the root cause?
4. Your application cannot connect to RDS, but the database status is Available. What will you investigate?
5. CPU utilization suddenly reaches 100% during business hours. What is your approach?
6. A developer reports that S3 is returning AccessDenied. How will you resolve it?
7. A private EC2 instance cannot access the internet. How will you troubleshoot?
8. An application works in one Availability Zone but fails in another. What will you investigate?
9. Your AWS monthly bill suddenly increases. How will you identify the source?
10. An EKS deployment is successful, but the application is not accessible. What will you check?

## **10. Recommended 8-year experience troubleshooting preparation**

| Experience level | Expected knowledge                                               |
| ---------------- | ---------------------------------------------------------------- |
| 1–2 years        | AWS fundamentals, EC2, S3, IAM                                   |
| 3–4 years        | VPC, RDS, ALB, CloudWatch                                        |
| 5–6 years        | Production incidents, networking, security, automation           |
| 7–8 years        | RCA, incident management, architecture, HA/DR, cost optimization |

**My recommendation:** Practise explaining each incident using this structure:

1. Incident identification
2. Impact assessment
3. Initial investigation
4. Root cause identification
5. Resolution
6. Validation
7. Root Cause Analysis (RCA)
8. Preventive measures

I can develop this into an **AWS Cloud Support Engineer – 8 Years Experience Interview Preparation Guide**, with 100 real-world production troubleshooting scenarios, step-by-step solutions, Linux commands, AWS CLI commands, and interview-ready answers.
