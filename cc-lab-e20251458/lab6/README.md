# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** La Vireak
- **Student ID:** e20251458
- **Learner Lab user name:** LA_VIREAK
- **Bucket name:** my-bucket-655537456849
- **Date completed:** 2026-11-30

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

I uploaded `book.png`, one `.jpg` file and one `.txt` file. The function made `png/`, `jpg/` and `txt/` and moved each file into its own folder.

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

1. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.

   1. My browser uploads the file to Amazon S3, which saves it as an object in the bucket. This is a PUT.
   2. The PUT matches the trigger, so S3 sends AWS Lambda an event with the bucket name and object key.
   3. Lambda runs `educative-lambda-function` with the permissions of the IAM role `LabRole`.
   4. The function reads the bucket and key from the event, copies the object into the folder named after its extension, and deletes the original.
   5. It lists the bucket, counts the files in each folder and prints the counts.
   6. Whatever it prints goes to Amazon CloudWatch Logs, in the log group `/aws/lambda/educative-lambda-function`.

2. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

   The function writes into the same bucket that triggers it. My upload is a PUT event, but `copy_object` creates a Copy event, so a PUT-only trigger ignores it. With All object create events, the copy would start the function again. With this code, that second run tries to copy the object onto itself. S3 refuses, the run fails and Lambda retries it. If the code wrote a new key every time, it would loop forever.

3. The function uses `LabRole`. Which two permissions does this role need for the function to work?

   - S3 access to the bucket, so it can read, copy, delete and list objects.
   - CloudWatch Logs access, so it can create the log group and stream and write log events.

4. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

   AWS runs it. Lambda provides and manages the servers. I pay per request and for compute time, which is the duration multiplied by the memory size, and nothing while the function is idle. S3 and CloudWatch Logs are billed separately.

## Problems and how I solved them (optional)

The log showed `[ERROR] KeyError: 'Contents'`, then `[ERROR] NoSuchKey` when Lambda retried the same request. I think two of my uploads ran close together. One run saw the other file still at the bucket root, took its name for a folder and found nothing under that prefix. It had already moved its own file by then, so the retries could not find the original key. I did not lose any files: all three folders exist, and the next run logged the right counts. Uploading one file at a time and waiting for it to move avoids this.

## AI note (optional)

An AI assistant suggested the likely cause of the two log errors. I checked it against the log: the failed runs share one RequestId, so they are retries, and the next run printed one file each for `jpg`, `png` and `txt`.

## Clean up

- [x] Lambda function deleted.
- [x] S3 bucket emptied and deleted.
