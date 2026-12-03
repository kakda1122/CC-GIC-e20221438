# Midterm Practical Exam — Variant 1 (Private Multi-AZ Web Tier)

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5619350=CHHEANG_KAKDA
- **Date completed:** 2026-12-03

## 1. VPC & Subnets
![VPC and 4 subnets](images/01-vpc-subnets.png)

## 2. Route Tables & NAT Gateway
![Private route table and NAT GW](images/02-route-tables-nat.png)

## 3. Security Group Chaining
![Web-SG allowing ALB-SG only](images/03-security-groups.png)

## 4. Target Group Health
![Two healthy targets across AZs](images/04-alb-targets-healthy.png)

## 5. Private EC2 Instances
![EC2 instances with no public IP](images/05-ec2-private-only.png)

## 6. Load Balancing Proof (Host #1 & Host #2)
![Browser host 1](images/06-browser-host1.png)
![Browser host 2](images/07-browser-host2.png)

## 7. Auto Scaling Self-Healing
![ASG replacement activity](images/08-asg-self-healing.png)

## Clean-Up Confirmation
- [ ] `portal-asg`, `portal-lt`, `portal-alb`, `portal-tg`, `midterm-nat` (+ Elastic IP released), `Web-SG`, `ALB-SG`, `midterm-igw`, and `midterm-vpc` deleted.
