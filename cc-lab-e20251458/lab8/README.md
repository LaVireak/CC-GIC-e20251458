# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Date completed:** 2026-11-30
- **Public estimate link:** https://calculator.aws/#/estimate?id=a9a0dae15d83390216597623871654cf30e9180e
- **CSV export:** [estimate.csv](estimate.csv)

---

## 1. Services added

![My Estimate with three services](images/01-services-added.png)

## 2. Load balancer configuration

![Elastic Load Balancing configuration](images/02-load-balancer.png)

## 3. EC2 configuration

![EC2 configuration](images/03-ec2.png)

## 4. Cost summary

![Estimate summary](images/04-summary.png)

| Service | Monthly cost (USD) | 12-month cost (USD) |
|---|---:|---:|
| Elastic Load Balancing | 51.47 | 617.64 |
| Amazon EC2 | 32.19 | 386.31 |
| Amazon RDS for MySQL | 244.92 | 2,939.04 |
| **Total** | **328.58** | **3,942.96** |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

   Amazon RDS for MySQL, at 244.92 of the 328.58 USD per month. That is about three quarters of the bill. I set it to Multi-AZ on a `db.m6g.large`, so I pay for a primary and a standby with their storage, all day, every day.

2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

   It drops from 244.92 to 122.46 USD a month, exactly half. What I lose is the standby copy in a second Availability Zone. If the instance or its zone fails, nothing takes over automatically, and the database is down until I recover or restore it.

3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

   Only one instance runs all the time. The second one runs for the 8 hours 30 minutes of peak, Monday to Friday. If I kept 2 running, I would also pay for the second one at night and on weekends when it has nothing to do.

4. Why is it useful to estimate the cost of an architecture **before** deploying it?

   I find out what the design costs before spending any money, and which part of it drives the bill. In this estimate it is the database, so I would first ask whether it needs to be that large and whether it needs Multi-AZ. Changing a plan is much easier than changing a running system.

## AI note (optional)

An AI assistant told me to set RDS Proxy, Database Insights and RDS Extended Support to No, since the lab does not ask for them and some start as Yes. I could see those defaults in the form, and with them off the RDS line in my summary and CSV is 244.92 USD.
