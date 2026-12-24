# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Date completed:** 2026-12-24
- **Public estimate link:** <https://calculator.aws/#/estimate?id=d8c4ba36c1b80731abe8e6d1342a1a5115f09ddd>
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

**My Estimate** with Elastic Load Balancing, Amazon EC2 and Amazon RDS for MySQL.

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

One Application Load Balancer in **US West (Oregon)**, with the LCU values that describe the expected traffic.

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

**t4g.small**, Linux, **On-Demand**, **Daily spike traffic** (Monday to Friday, baseline 1, peak 2) and **gp3** storage of **30 GB**.

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 244.92 | 2,939.04 |
| **Total** | **328.58** | **3,942.96** |

The values come from [estimate.csv](estimate.csv). The three 12-month costs add up to 3,942.99 because the calculator rounds each value separately.

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

   **Amazon RDS for MySQL**, at 244.92 USD of the 328.58 USD per month. The main reason is the **Multi-AZ** deployment: AWS runs a second, standby `db.m6g.large` in another Availability Zone, so both the instance and the storage cost twice as much as in Single-AZ. The database also runs all month, and `db.m6g.large` is a bigger and more expensive instance than the `t4g.small` used for EC2.

2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

   The RDS cost falls by half, from 244.92 to 122.46 USD per month, because there is only one instance and one copy of the storage to pay for. What I lose is **high availability**: there is no standby and no automatic failover. If the instance or its Availability Zone fails, the database is down until it is recovered or restored from a backup, and maintenance can cause longer downtime.

3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

   On-Demand instances are billed only for the hours they run. With this workload the calculator counts **706.1 instance hours** per month: from Monday to Friday one instance runs for 24 hours and the second one only for the 8.5 peak hours, so (24 + 8.5) × 5 days × 4.345 weeks. Two instances running all the time would need 2 × 730 = 1,460 hours. At 0.0168 USD per hour that is 11.86 USD instead of 24.53 USD per month, about half.

   The calculator counts 0 instances on Saturday and Sunday, because those days are not selected in the pattern. If the application must also run at weekends, a second pattern is needed and the cost is higher.

4. Why is it useful to estimate the cost of an architecture **before** deploying it?

   It shows whether the design fits the budget before any money is spent, and which service costs the most. Options such as Multi-AZ and Single-AZ, or different instance sizes, can be compared while they are still easy to change. The estimate can also be shared for approval, and later compared with the real bill to notice unexpected costs.
