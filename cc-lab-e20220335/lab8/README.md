# Cloud Lab 8 Submission — Cost Estimation

- **Student name:** Chea Chanminea
- **Student ID:** e20220335
- **Date completed:** 26/12/2026
- **Public estimate link:** I forgot to paste the link here <paste the link from the Share dialog here>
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
| Elastic Load Balancing | | |
| Amazon EC2 | | |
| Amazon RDS for MySQL | | |
| **Total** | | |

## 5. CSV export

![CSV export](images/05-csv-export.png)

## 6. Shared link

![Share dialog](images/06-share-link.png)

---

## Questions

1. Which service costs the most in your estimate? Give one reason from its configuration.

Answer: RDS costs the most. It is $285.07 per month. This is mainly because the estimate uses a relatively large `db.m6g.large` instance, 100 GB of gp2 storage, full monthly utilization, and a Multi-AZ deployment.


2. Change the RDS deployment from **Multi-AZ** to **Single-AZ** (do not save it in your shared estimate). How does the RDS cost change, and what do you lose by choosing Single-AZ?

Answer: Switching RDS from Multi-AZ to Single-AZ should make the RDS estimate lower—about half of the current $285.07/month in this configuration (roughly $142.54/month), though I would verify the exact amount shown by the Pricing Calculator. The 12-month cost would similarly drop to roughly $1,710 rather than $3,420.84. The trade-off is that I would lose the standby instance and the automatic failover/high availability provided by Multi-AZ. Single-AZ is more exposed to an outage affecting the selected Availability Zone.

3. The EC2 workload uses **Daily spike traffic** (1 instance, 2 at peak). Why is this cheaper than running 2 instances all the time?

Answer: The EC2 setup is cheaper because only one instance is running as the baseline, and the second instance is used only during the 8-hour-30-minute weekday peak. Running two instances continuously would require paying for the second instance outside those peak periods as well.

4. Why is it useful to estimate the cost of an architecture **before** deploying it?

Answer: Estimating before deployment helps compare architecture choices and identify expensive components before real charges begin. It also makes budgeting easier and lets me test trade-offs, such as availability versus cost, without creating the resources.

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.
