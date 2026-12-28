## **Module 9: EKS, Docker and Kubernetes (81–90)**

[5 Ways to Run Your Containerized App on AWS in 2026](https://images.openai.com/static-rsc-4/OVbyrmiPIwvXeL7JJmqwGR8sCBUzRkg0AE7ccVKGGa3Lf_B7RZ79XSBNoLizMqXNLY2RPXemBABqyP2dP_1EX1nJusjmRDdpZCp3BWx854P0WpjJysg4Xy3uWqcZY7x5lPD-rU5EVKNxsJMXqI4nu_RvKHQuVU-efpnGaFcmVNU?purpose=inline)

[cloudqubes.com](https://cloudqubes.com/blog/5-ways-to-run-your-containerized-app-on-aws-in-2026?utm_source=chatgpt.com)

### **Scenario 81. Kubernetes pod stuck in Pending**

```bash
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl get nodes
kubectl get events -A --sort-by=.lastTimestamp
```

```bash
aws eks describe-cluster \
  --name <cluster-name> \
  --region ap-south-1
```

**Root causes:** Insufficient CPU/memory, node selector mismatch, taints, PVC or scheduling constraints.

**Interview answer:** "I would inspect pod events and scheduler messages. I would determine whether the issue is resource capacity, node scheduling constraints or storage provisioning."

### **Scenario 82. Pod is in CrashLoopBackOff**

```bash
kubectl describe pod <pod-name>
kubectl logs <pod-name> --previous
kubectl get pod <pod-name> -o yaml
```

**Root causes:** Application crash, invalid configuration, missing secrets, failed health probes or insufficient resources.

**Resolution:** Inspect previous container logs, events, environment variables, probes and resource limits.

### **Scenario 83. ImagePullBackOff in EKS**

```bash
kubectl describe pod <pod-name>
kubectl get pods -A
```

```bash
aws ecr describe-images \
  --repository-name <repository-name> \
  --region ap-south-1
```

**Root causes:** Wrong image tag, missing repository, ECR authentication or IAM permission issues.

**Resolution:** Validate image URI, tag, ECR access, node/pod identity configuration and repository availability.

### **Scenario 84. Kubernetes worker node shows NotReady**

```bash
kubectl describe node <node-name>
kubectl get nodes -o wide
kubectl get events -A
```

```bash
aws eks describe-nodegroup \
  --cluster-name <cluster-name> \
  --nodegroup-name <nodegroup-name>
```

**Root causes:** Kubelet failure, node resource exhaustion, CNI issue or connectivity problem.

**Resolution:** Investigate node health, kubelet, networking and EC2 instance status. Drain or replace nodes only using an approved workload-safe procedure.

### **Scenario 85. Kubernetes Service is not accessible**

```bash
kubectl get svc
kubectl get endpoints <service-name>
kubectl describe svc <service-name>
kubectl get pods --show-labels
```

**Root causes:** Incorrect selectors, target port mismatch, pod readiness or network policy.

**Resolution:** Validate service selectors, endpoints, port mappings and pod health.

### **Scenario 86. EKS application is not accessible through Ingress**

```bash
kubectl get ingress -A
kubectl describe ingress <ingress-name>
kubectl get pods -n kube-system
```

```bash
aws elbv2 describe-load-balancers
aws elbv2 describe-target-groups
```

**Root causes:** AWS Load Balancer Controller issue, incorrect annotations, missing permissions or target group health.

**Resolution:** Inspect controller logs, IAM permissions, ingress rules, ALB configuration and target health.

### **Scenario 87. EKS pods cannot access RDS**

```bash
kubectl exec -it <pod-name> -- sh
nslookup <rds-endpoint>
nc -vz <rds-endpoint> 3306
```

**Resolution:** Check pod-to-VPC connectivity, Security Groups for Pods where applicable, node Security Groups, RDS Security Groups, routing and credentials.

### **Scenario 88. Docker container exits immediately**

```bash
docker ps -a
docker logs <container-id>
docker inspect <container-id>
docker events --since 1h
```

**Root causes:** Main process exits, invalid command, missing environment variables, application failure.

**Resolution:** Inspect container logs, entrypoint, environment and exit code.

### **Scenario 89. Docker container cannot communicate with another container**

```bash
docker network ls
docker network inspect <network-name>
docker inspect <container-id>
docker exec -it <container-id> sh
```

**Resolution:** Verify network membership, container DNS, exposed/listening ports and application bind address.

### **Scenario 90. EKS deployment is successful but application version does not update**

```bash
kubectl rollout status deployment/<deployment-name>
kubectl rollout history deployment/<deployment-name>
kubectl describe deployment <deployment-name>
kubectl get pods -o wide
```

**Root causes:** Reused image tag, incorrect image pull policy, stale manifest or rollout configuration.

**Resolution:** Use immutable image tags or digests, verify the deployed image and confirm rollout completion.
