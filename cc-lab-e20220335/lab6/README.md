# Cloud Lab 6 Submission — S3 Events with AWS Lambda

- **Student name:** Chea Chanminea
- **Student ID:** e20220335
- **Learner Lab user name:** voclabs/user5619252=CHEA_CHANMINEA
- **Bucket name:** my-bucket-678186502705
- **Date completed:** 14/12/2026

---

## Files sorted by type

![Uploaded file moved into its type folder](images/01-s3-organized.png)

Which files did you upload, and which folders did the function create?

## CloudWatch logs

![CloudWatch log events](images/02-cloudwatch-logs.png)

## Function code

My function code is in [lambda_function.py](lambda_function.py).

---

## Questions

I. Describe, step by step, what happens from the moment you click **Upload** until the log line appears in CloudWatch. Name each AWS service involved.
1. I click Upload in the S3 console, and S3 stores the file as a new object in the bucket.
2. S3 sees that the upload was a PUT event, and because I configured an event notification on the bucket, it sends a message about the event to Lambda. The message contains the bucket name and the object key.
3. Lambda receives the event, starts an execution environment if one isn't already running, and runs my function with the event as input.
4. The function runs its code and prints or logs a line, for example the name of the file that was uploaded.
5. Lambda sends everything the function prints to CloudWatch Logs, into a log group called /aws/lambda/educative-lambda-function.
6. In CloudWatch, I open that log group, then the newest log stream, and the line appears there.

    The services involved are S3, Lambda and CloudWatch Logs. IAM is also involved, because LabRole gives the function permission to run and write logs.

II. Why was the trigger limited to **PUT** events? What would happen with **All object create events**?

I limited the trigger to PUT so the function runs only when a file is uploaded with a normal upload. All object create events also includes POST, COPY and multipart upload completion. With that choice, the same file can fire the function more than once, or a copy made inside the bucket can fire it again. Each of those would write extra log lines and cost extra invocations. Choosing only PUT makes the result predictable: one upload, one log line.

If the function wrote its output back into the same bucket, All object create events could even cause a loop, where each new file triggers the function again.

III. The function uses `LabRole`. Which two permissions does this role need for the function to work?
1. Permission for Lambda to run under this role: the role must trust the Lambda service, so Lambda can assume it when it runs my function.
2. Permission to write logs to CloudWatch Logs: logs:CreateLogGroup, logs:CreateLogStream and logs:PutLogEvents. Without them, the function still runs but no log line appears.

IV. You never started or stopped a server in this lab. Who runs your code, and what do you pay for?

AWS Lambda runs my code. It is serverless, so AWS owns the servers, and I only provide the function. I never started, patched or stopped anything.

I pay only for what is used:

1. The number of requests: each time the function is invoked.
2. The execution time, multiplied by the memory I gave the function (billed in GB-seconds).

When no one uploads a file, nothing runs and I pay nothing for compute. This is different from EC2, where I pay for the instance for every hour it is running, even if no one uses it. There are small extra costs for S3 storage and CloudWatch log storage.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [done] Lambda function deleted.
- [done] S3 bucket emptied and deleted.
