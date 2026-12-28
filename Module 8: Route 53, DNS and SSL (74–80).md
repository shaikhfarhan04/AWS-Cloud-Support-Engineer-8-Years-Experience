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
