# AWS Static Website Hosting and S3 Storage Management

## Project Overview

This project demonstrates hosting a static website using Amazon S3 and managing storage access and object versions.

## AWS Services used
.Amazon S3
.AWS IAM
.S3 Versioning
.S3 Bucket Policy

## Architecture
User Browser
    |
    v
Amazon S3 Static Website Endpoint
    |
    v
S3 bucket
    |
    +-- index.html
    |
    +-- style.css

## Implementation

1. Created an S3 bucket.
2. Uploaded HTML and CSS website files.
3. Enabled static website hosting.
4. Configured a bucket policy for public read acess.
5. Enabled S3 Versioning.
6. uploaded multiple versions of a tedt file to understand object version management
7. Created and reviewed an IAM read-only policy for the project bucket.

## IAM Policy

Created a policy named PortfolioBucketReadOnly with the following permissions:

1. s3:ListObject
2. s3:GetObject

The policy was created and reviewed but not attched to an IAM identity.

## Security
The website bucket allows public read access to its objects. No confidential information should be stored in this public bucket.

## Learning Outcomes 

.S3 bucket creation and configuration
.static website hosting
.Bucket Policies and public access
.IAM policies and least privilege
.S3 object versioning
