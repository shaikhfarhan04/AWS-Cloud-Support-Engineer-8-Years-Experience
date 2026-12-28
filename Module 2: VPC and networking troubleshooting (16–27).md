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

