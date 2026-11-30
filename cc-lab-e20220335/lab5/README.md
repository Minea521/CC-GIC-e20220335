# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Chea Chanminea
- **Student ID:** e20220335
- **Learner Lab user name:** voclabs/user5619252=CHEA_CHANMINEA
- **Date completed:** 12/1/2026

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

Your `clab-imagestore-…` bucket with its public access settings and bucket policy visible.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

`aws-dbo-sql` with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The `aws-dbo-aurora` cluster with the status **Available** and its writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and its partition key `post_id` visible.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

The EC2 instance terminal after `npm start`, showing that the application started.

![Application started in the terminal](images/07-app-start.png)

The application running in your browser at `http://<Public_IP_of_EC2>:5173`, with the address bar visible.

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

One collage of the resources you created: EC2 instance, security group, RDS and Aurora databases, DynamoDB table and S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup or login page and a sample post you created.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

Screenshots of any error messages you met, and what you did about them.

---

## Questions

1. The reader endpoint sends read connections to the Aurora replicas. My cluster has no replica, so the only instance that can answer is the writer (primary) instance. The application still works because the reader endpoint falls back to the writer, so login reads the same data that signup wrote. The drawback is that there is no read scaling and no failover copy.
2. The user_post table in RDS holds the structured, relational part: the post ID and the username it belongs to. The posts table in DynamoDB holds the content of each post, looked up by its post ID. /get_posts first queries RDS to get the post IDs (and usernames), then uses each post ID to fetch the content from DynamoDB. It combines the two results in Python and returns one list. There is no SQL join, because the two databases can't join each other, so the post ID is the shared key.
3. The ID is the username plus the time (%H:%M:%S), so it is only unique per user per second of the day.

    - Two posts in the same second: both get the same ID. In DynamoDB the second write replaces the first, so one post is lost. In SQL with a primary key, the insert would fail with a duplicate-key error.
   - Same time on different days: the ID has no date, so the later post collides with the earlier one and overwrites it or fails.

    A better ID would include the date and microseconds, or use a random UUID.
4. Posts are simple items that I always look up by a key (the post ID), and there can be a lot of them. DynamoDB is NoSQL, so it needs no fixed schema, it is fast for key lookups, and it scales automatically. The relational database is kept for structured data with relationships, like users and the link between a user and a post.
5. Plain-text passwords: if the database is leaked or someone gets read access, every password is exposed immediately. People reuse passwords, so other accounts are at risk too. Passwords should be hashed with something like bcrypt.
Public S3 bucket: anyone on the internet can read and download every object, so a private or sensitive file put there by mistake is exposed. It can also be used to serve your content for free, which raises costs.
## Clean up

- [Done] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [Done] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [Done] S3 bucket emptied and deleted.
- [Done] DynamoDB table `posts` deleted.
