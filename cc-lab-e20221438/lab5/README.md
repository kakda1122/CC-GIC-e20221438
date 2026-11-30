# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5619350=CHHEANG_KAKDA
- **Date completed:** 2026-11-30

---

## 1. Security Group Rules

`aws-database-options-security-group` with its inbound rules (SSH port 22, Custom TCP ports 8000 and 5173) and its outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` in the **Running** state with `aws-database-options-security-group` attached.

![EC2 instance running](images/02-ec2-running.png)

![EC2 instance details](images/02b-ec2-details.png)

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

On the first `npm start`, the FastAPI backend started on port 8000 but the Vite frontend (`npm run dev:frontend`) exited with code 1. Vite failed with `EACCES: permission denied` while writing its temporary `vite.config.js.timestamp-….mjs` file inside `/DatabaseOptions/socialmedia`, because that folder is owned by `root` and not by the login user.

![Vite permission error](images/11-error-vite-permission.png)

Fix: give the login user ownership of the project folder, then start the application again.

```bash
sudo chown -R $USER:$USER /DatabaseOptions
cd /DatabaseOptions/socialmedia
npm start
```

---

## Questions

1. **Which instance answers the reader endpoint?**
   With no Aurora Replica in the cluster, the reader endpoint resolves to the only instance, `aws-dbo-aurora-instance-1`, which is the writer. The reader endpoint always points to at least one available instance, and the writer can serve reads as well as writes. Both endpoints therefore reach the same database, so a user who signs up through the writer endpoint can log in through the reader endpoint.

2. **How is a post split between RDS and DynamoDB?**
   The `user_post` table in RDS stores the relational part of a post: which user owns which `post_id`, plus metadata such as the image location in S3. The `posts` table in DynamoDB stores the post content itself, keyed by `post_id`. `/get_posts` first queries `user_post` in RDS to get the list of post IDs and their owners, then looks up each `post_id` in DynamoDB and merges the two results into one post object for the frontend.

3. **What if two post IDs collide?**
   The ID is `username + HH:MM:SS`, so it is not unique. Two posts by the same user in the same second get the same ID. Two posts by the same user on different days at the same time of day get the same ID too, because the date is not part of it. In DynamoDB, `put_item` with an existing partition key replaces the old item, so the earlier post's content is silently overwritten. In RDS, the second insert either fails on a primary key conflict or creates a duplicate row pointing at the overwritten content. A UUID or a full timestamp with date and milliseconds would avoid this.

4. **Why does post content go into DynamoDB?**
   Post content is semi-structured and varies from post to post (text, captions, optional fields), and the application only reads it by `post_id`. DynamoDB is a key-value / document store with a flexible schema, fast single-key lookups and on-demand scaling for a high volume of reads and writes. User accounts and the user-to-post relationship are structured and relational, so they stay in SQL.

5. **Risks of the two shortcuts**
   - **Plain-text passwords:** anyone who reads the `users` table (a leaked backup, a SQL injection, an admin) gets every password directly, and because people reuse passwords, this also exposes their other accounts. Passwords should be stored as salted hashes (bcrypt, Argon2).
   - **Public-read S3 bucket:** anyone who knows or guesses an object URL can download every uploaded image, including private ones, without logging in. It can also generate data-transfer costs from outside traffic. Pre-signed URLs or CloudFront with restricted access would be safer.

## Clean up

- [ ] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [ ] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [ ] S3 bucket emptied and deleted.
- [ ] DynamoDB table `posts` deleted.
