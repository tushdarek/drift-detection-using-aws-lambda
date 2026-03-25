# Infrastructure Drift Detection and Automated Remediation using Terraform & AWS Lambda

## 📌 Project Overview

This project demonstrates how to detect and automatically remediate infrastructure drift in AWS using:

- Terraform (Infrastructure as Code)
- AWS Lambda (Auto Remediation)
- EventBridge (Scheduled Trigger)
- CloudWatch Logs (Monitoring)

Configuration drift occurs when manual changes are made in AWS that differ from Terraform-defined infrastructure.

---

## 🏗️ Architecture

![Architecture](images/Architecture.png)

### 🔁 Workflow

1. Terraform provisions infrastructure
2. Manual changes introduce drift
3. EventBridge triggers Lambda periodically
4. Lambda detects drift
5. Lambda restores correct configuration
6. Logs are stored in CloudWatch

---

## ⚙️ Infrastructure Provisioned (Terraform)

![Infrastructure Created](images/infrastructure%20created%20using%20terraform.png)

Resources created:
- EC2 Instance
- Security Group
- S3 Bucket

---

## 🧪 Drift Simulation

### 🔴 EC2 Tag Drift

![EC2 Tags Before](images/ec2-tags%20before%20remediation.png)

Manual change:

```
Environment = dev
```

---

### 🔴 Security Group Drift

![SG Before](images/sg%20before%20remediation.png)

Manual change:
- Added port 80 (HTTP)
- Opened access to `0.0.0.0/0`

---

## 🔍 Drift Detection

Drift is detected using:

- AWS EventBridge (Scheduled rule)
- Lambda function execution

![EventBridge Rule](images/drift-check-rule.png)

---

## ⚡ Lambda Auto Remediation

![Lambda Function](images/lambda%20function.png)

Lambda performs:
- Detect EC2 tag mismatch
- Restore correct tags
- Remove unwanted security group rules
- Reapply correct rule (port 22)

---

## 🔄 Remediation Results

### ✅ EC2 Tags Restored

![EC2 Tags After](images/ec2-tags-after%20remedy.png)

Correct state:

```
Environment = prod
```

---

### ✅ Security Group Fixed

![SG After](images/sg%20after%20remedy.png)

Correct state:
- Only port 22 allowed

---

## 📊 Logging & Monitoring

All actions are logged in:

- Amazon CloudWatch Logs

Example logs:

```
Drift detected
Restoring EC2 tags
Security group corrected
Remediation successful
```

---

## 🚀 How to Run the Project

### 1. Initialize Terraform
```bash
terraform init
```

### 2. Deploy Infrastructure
```bash
terraform apply
```

### 3. Create Lambda (Manually)
- Paste `lambda_function.py` code
- Attach required IAM permissions

### 4. Create EventBridge Rule
- Schedule: `rate(5 minutes)`
- Target: Lambda

### 5. Simulate Drift
- Modify EC2 tag → `prod` → `dev`
- Add SG rule → Port 80

### 6. Observe Auto Remediation
- Wait for Lambda execution
- Check CloudWatch logs

---

## 📦 Project Deliverables

- ✅ Terraform code
- ✅ Lambda function
- ✅ Drift simulation proof
- ✅ Remediation proof
- ✅ CloudWatch logs
- ✅ Architecture diagram

---

## 🧠 Key Learnings

- Infrastructure as Code (Terraform)
- Drift detection strategies
- Automated remediation using Lambda
- AWS Event-driven architecture
- Cloud monitoring with CloudWatch

---

## 🎯 Conclusion

This project ensures infrastructure consistency by:

- Detecting unauthorized changes
- Automatically restoring approved configurations
- Maintaining compliance with Infrastructure as Code principles