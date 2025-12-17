# oddball-code-challenge-repo-1765990532010-bergman-devops-engineer

# Coding Challenge

## Problem Description
Hi Josh, this coding challenge is designed for the DevOps Engineer position you are applying for. The challenge is of intermediate level and will test your knowledge of AWS services, Terraform, and general DevOps practices.

## Requirements
- Create a Terraform configuration that provisions an AWS EC2 instance and an S3 bucket.
- Implement an AWS Lambda function that triggers every time a new file is uploaded to the S3 bucket.
- Ensure that the EC2 instance can access the S3 bucket securely.
- The solution should include error handling within the Lambda function.

## Technical Specifications  
- Use Terraform version 1.x.
- The EC2 instance should run Amazon Linux 2.
- The Lambda function should be written in Python 3.x.
- Ensure that the S3 bucket is private and has the appropriate permissions for the Lambda function to access it.

## Starter Files

### File 1: `main.tf`
```hcl
provider "aws" {
  region = "us-east-1"
}

resource "aws_instance" "web_server" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "MyWebServer"
  }
}

resource "aws_s3_bucket" "my_bucket" {
  bucket = "my-unique-bucket-name-12345"
  acl    = "private"
}

resource "aws_lambda_function" "s3_trigger" {
  function_name = "s3TriggerFunction"
  handler       = "lambda_function.lambda_handler"
  runtime       = "python3.8"
  s3_bucket     = aws_s3_bucket.my_bucket.bucket
  s3_key        = "lambda_function.zip"

  # Add the IAM role here
  role = "arn:aws:iam::123456789012:role/execution_role"
}
```

### File 2: `lambda_function.py`  
```python
import json
import boto3

def lambda_handler(event, context):
    s3 = boto3.client('s3')
    bucket = event['Records'][0]['s3']['bucket']['name']
    key = event['Records'][0]['s3']['object']['key']

    # Intentionally left out error handling
    response = s3.get_object(Bucket=bucket, Key=key)
    
    # Process the file
    print(response['Body'].read().decode('utf-8'))

    return {
        'statusCode': 200,
        'body': json.dumps('File processed successfully!')
    }
```

### File 3: `variables.tf` (if applicable)
```hcl
variable "region" {
  description = "The AWS region to deploy to"
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  default     = "t2.micro"
}
```

## Sample Data (if applicable)
This is a sample CSV file structure for the S3 bucket:
```
filename,data
file1.txt,Hello World
file2.txt,Sample Data
```

## Evaluation Criteria
- Correctness of the Terraform configuration and its ability to provision the specified resources.
- Functionality of the Lambda function and its ability to read from the S3 bucket.
- Code quality, including readability and maintainability.

## Submission Instructions
Please submit your completed files as a ZIP archive containing `main.tf`, `lambda_function.py`, and `variables.tf`. Ensure that your code runs without errors and adheres to the specifications provided.