# Week 10 - Event Driven Architecture with S3 + Lambda

## 📌 Task Description
Create an **S3 bucket** that automatically triggers a **Lambda function** whenever a new file is uploaded.

The Lambda function should:
- Capture the event details (e.g., file name, bucket name).
- Log the details to **CloudWatch Logs**.
- (Optional) Extend functionality such as sending email notifications using **Amazon SES**.

---

## ⚙️ Implementation Steps

### 1. Created S3 Bucket
- Bucket name: `week10-lambda-trigger-bucket`
- Configured to trigger events on **ObjectCreated (PUT)**.

### 2. Created Lambda Function
- Name: `s3UploadTriggerFunction`
- Runtime: **Python 3.9**
- Role: Lambda basic execution role
- Event source: **S3 bucket** (Object Created → Trigger Lambda)

### 3. Lambda Function Code

```python
import json

def lambda_handler(event, context):
    # Get file details from the event
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    print(f"File uploaded: {key} in bucket {bucket}")

    # Return response
    return {
        'statusCode': 200,
        'body': json.dumps(f"File uploaded: {key}")
    }
