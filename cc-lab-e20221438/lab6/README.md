# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Chheang Kakda
- **Student ID:** e20221438
- **Learner Lab user name:** voclabs/user5812443=CHHEANG_KAKADA_2
- **Bucket name:** `my-bucket-041337119487`
- **Date completed:** 2026-12-19

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

I uploaded four files, one at a time: `cloud-logo.png`, `lambda-icon.png`, `notes.txt` and `lab6-report.pdf`. After each upload the function moved the file into a folder named after its extension. It created the folders `png/` (2 files), `txt/` (1 file) and `pdf/` (1 file), and no file is left at the bucket root.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

Each upload created a new invocation in the log group `/aws/lambda/educative-lambda-function`. Each run prints one line for every folder in the bucket, so the counts grow with each upload: `We have 1 png file(s).` after the first PNG, `We have 2 png file(s).` after the second, then `We have 1 txt file(s).` is added after `notes.txt` and `We have 1 pdf file(s).` after `lab6-report.pdf`. Every invocation ends with `END` and `REPORT` lines, and none logged an error.

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

   1. The browser sends the file to **Amazon S3** with a PUT request, and S3 stores the object at the bucket root.
   2. The S3 event notification for `s3:ObjectCreated:Put` fires and S3 invokes **AWS Lambda** asynchronously, passing an event that contains the bucket name and the object key.
   3. Lambda starts `educative-lambda-function` with the permissions of the **IAM** role `LabRole`.
   4. The function reads the extension, calls S3 `copy_object` to copy the file to `<type>/<name>`, then `delete_object` to remove the original.
   5. It calls `list_objects_v2` to count the files in each folder and prints `We have N <type> file(s).`.
   6. Lambda sends everything the function prints to **Amazon CloudWatch Logs**, into a log stream of the log group `/aws/lambda/educative-lambda-function`, where I read the lines.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

   The function writes to the same bucket that triggers it. An upload is a PUT event, but the function's own `copy_object` is a COPY event, so with only PUT the copy does not start the function again. With **All object create events**, the copy into `png/cloud-logo.png` would invoke the function a second time. It would then try to copy `png/cloud-logo.png` onto the same key, which S3 rejects, so that run fails and Lambda retries it. Code that wrote a new key each time would loop forever and keep generating cost.

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

   - **Amazon S3 access** on the bucket: `s3:GetObject` and `s3:PutObject` for `copy_object`, `s3:DeleteObject`, and `s3:ListBucket` for `list_objects_v2`.
   - **CloudWatch Logs access** to write its output: `logs:CreateLogGroup`, `logs:CreateLogStream` and `logs:PutLogEvents`.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

   AWS runs the code. Lambda is serverless: AWS provides, scales and patches the compute environment and starts it only when an event arrives. I pay only for the number of requests (invocations) and for the compute time used, measured in milliseconds and scaled by the memory configured. Nothing is charged while no file is uploaded.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
