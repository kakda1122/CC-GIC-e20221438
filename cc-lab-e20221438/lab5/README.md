# Cloud Lab 5 Submission — AWS Database Lab

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5812443=CHHEANG_KAKADA_2
- **Date completed:** 2026-12-19

---

## 1. Security Group Rules

`aws-database-options-security-group` (default VPC) with its three inbound rules (SSH 22, Custom TCP 8000 and Custom TCP 5173, all from `0.0.0.0/0`) and its default outbound rule.

![Security group rules](images/01-security-group.png)

## 2. EC2 Instance Running

`aws-database-options-lab-instance` (Ubuntu 24.04, `t2.micro`) in the **Running** state, with `aws-database-options-security-group` attached on the Security tab.

![EC2 instance running](images/02-ec2-running.png)

## 3. S3 Bucket

The `clab-imagestore-e20221438-v2` bucket with **Block all public access** turned off and the `BucketAccess` bucket policy that allows public `s3:GetObject`.

![S3 bucket permissions](images/03-s3-bucket.png)

## 4. RDS DB Instance

The RDS for MySQL instance `aws-dbo-sql` (`db.t4g.small`, initial database `educative_db`) with the status **Available** and its endpoint visible.

![RDS DB instance](images/04-rds-sql.png)

## 5. Aurora DB Status

The Aurora MySQL cluster `aws-dbo-aurora` and its instance `aws-dbo-aurora-instance-1` (`db.t4g.medium`) with the status **Available**, and the writer and reader endpoints visible.

![Aurora DB status](images/05-aurora-cluster.png)

## 6. DynamoDB Table

The `posts` table with the status **Active** and the partition key `post_id (String)`.

![DynamoDB table](images/06-dynamodb-table.png)

## 7. Application Configuration and Testing

`axiosConfig.js` points to `http://<EC2_Public_IP>:8000`. In `backend.py` I filled in the Aurora writer and reader endpoints, the RDS endpoint, the passwords, the S3 bucket name and the Learner Lab session credentials. The credentials are not shown in this report or in any screenshot.

The EC2 terminal after `npm start`, with the FastAPI backend on port 8000 and the Vite frontend on port 5173 both running:

![Application started in the terminal](images/07-app-start.png)

The application in the browser at `http://<EC2_Public_IP>:5173`, with the address bar visible:

![Application in the browser](images/08-app-browser.png)

## 8. Final Infrastructure

A collage of all the resources I created: the EC2 instance, the security group, the RDS and Aurora databases, the DynamoDB table and the S3 bucket.

![Final infrastructure](images/09-final-infrastructure.png)

## 9. Signup and Sample Post

The signup/login page and a sample post created through the application.

![Signup and sample post](images/10-signup-post.png)

## Errors and troubleshooting (optional)

1. **Vite exited with code 1 (`EACCES: permission denied`).** On my first attempt, the FastAPI backend started on port 8000, but the Vite frontend (`npm run dev:frontend`) exited with code 1. Vite could not write its temporary `vite.config.js.timestamp-….mjs` file inside `/DatabaseOptions/socialmedia`. The user data script runs as `root`, so the folder belongs to `root`, and I had started the app as the `ubuntu` user. Fix: run `sudo su` first, as the lab says, then start the app. Screenshot 07 shows both servers running after this fix.

   ```bash
   sudo su
   cd /DatabaseOptions && source venv/bin/activate
   cd /DatabaseOptions/socialmedia && npm start
   ```

2. **S3 bucket name not available.** `clab-imagestore-e20221438` was still taken by my previous Learner Lab account, and S3 bucket names are global (`BucketAlreadyExists`). I used `clab-imagestore-e20221438-v2` instead, which still starts with `clab-imagestore` as the lab requires.

---

## Questions

1. Signup writes to the Aurora **writer** endpoint and login reads from the **reader** endpoint. Your cluster has no Aurora Replica. Which instance answers the reader endpoint, and why does the application still work?

   The cluster has no Aurora Replica, so the reader endpoint resolves to the only instance, `aws-dbo-aurora-instance-1`, which is the writer. When a cluster has no replicas, Aurora points the reader endpoint at the primary instance, and the primary can serve reads as well as writes. `/signup` writes through the writer endpoint and `/login` reads through the reader endpoint, but both reach the same instance and the same `users` table. A user who has just signed up can therefore log in at once, with no replication delay.

2. A post is split between the `user_post` table in RDS and the `posts` table in DynamoDB. What does each one store, and how does `/get_posts` join them?

   - The RDS table `user_post` stores only the ownership link: `id` (the post ID) and `username`.
   - The DynamoDB table `posts` stores the post itself under `post_id`: `title`, `content`, and `media` when a file was uploaded. `media` is the public S3 URL of the uploaded file.
   - `/get_posts` joins them in application code, not with SQL. It runs `SELECT id, username FROM user_post` on RDS, then calls `get_item(Key={'post_id': id})` on DynamoDB for each row. It adds the `username` from SQL to the DynamoDB item and returns the merged list. If a post ID has no matching DynamoDB item, the request fails with an error.

3. The post ID is the username followed by the time (`%H:%M:%S`). What happens if the same user publishes two posts in the same second, or on two different days at the same time?

   The ID is `username + HH:MM:SS` (for example `alice14:05:09`), with no date and no milliseconds. If the same user posts twice in the same second, or on two different days at the same time of day, both posts get the same ID. `/create_post` first runs a plain `INSERT INTO user_post` on RDS, where `id` is the primary key. That insert fails with a duplicate-key error, so the API returns `500 Error creating Post` and the second post is lost. The S3 upload and the DynamoDB `put_item` never run, so the first post stays intact. On its own, DynamoDB `put_item` would silently overwrite the first post. A UUID, or a full timestamp with date and milliseconds, would make the ID unique.

4. Why does the post content go into DynamoDB instead of a SQL table, according to the lab's database design?

   In the lab's design, post content is semi-structured: posts have a title and content, and only some have a `media` URL. The app only ever reads a post by its key, `post_id`. A NoSQL key-value/document store such as DynamoDB fits this well: it needs no fixed schema, looks up single keys fast, and scales on demand as the number of posts grows. User accounts (`users`) and the user-to-post relationship (`user_post`) are small, structured and relational, so they stay in SQL databases.

5. The `users` table stores the password exactly as the user typed it, and the S3 bucket allows anyone to read its objects. Name one risk of each choice.

   - **Plain-text passwords:** anyone who can read the `users` table (a leaked backup or snapshot, SQL access, an admin) sees every password directly. `/login` and `/all` even return the password column in their responses. People reuse passwords, so this also exposes their other accounts. Passwords should be stored as salted hashes (bcrypt or Argon2).
   - **Public-read S3 bucket:** anyone who knows or guesses an object URL (`posts/<post_id>/<filename>`) can download any uploaded file without logging in, including files meant to be private. Outside traffic can also add data-transfer costs. Pre-signed URLs, or CloudFront with Origin Access Control, would be safer.

## Clean up

- [x] EC2 instance terminated and `aws-database-options-security-group` deleted.
- [x] RDS instance `aws-dbo-sql` and Aurora cluster `aws-dbo-aurora` deleted.
- [x] S3 bucket emptied and deleted.
- [x] DynamoDB table `posts` deleted.
