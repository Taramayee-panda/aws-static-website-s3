# AWS Static Website Hosting and S3 Storage Management

## 1. Project Overview

This project demonstrates static website hosting using Amazon S3, object version management, and AWS access-control configuration.

## 2. AWS Services Used

- Amazon S3
- AWS IAM
- S3 Static Website Hosting
- S3 Bucket Versioning
- S3 Bucket Policy

## 3. Architecture

```text
        User Browser
             |
             v
    S3 Website Endpoint
             |
             v
       Amazon S3 Bucket
          /       \
         v         v
    index.html   style.css
```

## 4. Implementation

1. Created an S3 bucket named tara-cloud-portfolio-2027.
2. Uploaded index.html and style.css.
3. Enabled static website hosting.
4. Configured a bucket policy for public read access.
5. Enabled S3 bucket versioning.
6. Uploaded multiple versions of a test object.
7. Practised restoring earlier object content.
8. Created and reviewed an IAM read-only policy.

## 5. IAM Configuration

Policy name: PortfolioBucketReadOnly

Permissions:
- s3:ListBucket
- s3:GetObject

The policy was created and reviewed but was not attached to an IAM identity.

## 6. Security Considerations

- Public read access is enabled for website objects.
- Sensitive information must not be stored in the public bucket.
- IAM permissions should follow least privilege.
- AWS credentials must never be committed to GitHub.

## 7. Learning Outcomes

- S3 bucket creation and management
- Static website hosting
- Bucket policies and access permissions
- Object versioning and recovery
- IAM policies
- Git and GitHub version control

## 8. Project Status

Implemented and validated successfully.

- Hosted a static website using Amazon S3.
- Configured public read access using an S3 bucket policy.
- Enabled and tested S3 bucket versioning.
- Verified object recovery using multiple object versions.
- Created and reviewed an IAM read-only policy.
- Tested public website accessibility in normal and incognito browsing.
- Published project source code and documentation on GitHub.