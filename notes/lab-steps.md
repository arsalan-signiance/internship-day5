# Day 5 Lab Steps — S3 + Versioning + Encryption + CloudFront

## 1) S3 Bucket Setup
- Created an S3 bucket: `day5-arsalan-s3`
- Region: `us-east-1`
- Uploaded website files:
  - `index.html`
  - `error.html`

## 2) Bucket Policy (Public Read) Attempt (Lab)
When trying to save a public bucket policy, I received an error:
- "Your bucket policy changes can't be saved..."

Possible causes:
- Missing IAM permission: `s3:PutBucketPolicy`
- Block Public Access settings prevented public access
- Org-level restrictions / SCP (in company accounts)

## 3) S3 Versioning
- Enabled Versioning on the bucket
- Uploaded multiple versions of `index.html`
- Verified multiple versions are visible under object "Versions" tab

## 4) S3 Default Encryption (SSE-S3)
- Enabled Default encryption using SSE-S3
- Verified on object metadata:
  - Server-side encryption: `AES-256` (SSE-S3)

## 5) CloudFront with S3 (OAC)
- Created a CloudFront Distribution
- Origin set to S3 bucket (S3 REST endpoint)
- Enabled Origin Access Control (OAC)
- Updated bucket policy to allow CloudFront service principal access
- Set Default root object: `index.html`
- Tested using CloudFront domain:
  - `d20vky94d2bleq.cloudfront.net/`

## 6) Cache Invalidation
- After changes, created invalidation: `/*`
- Verified latest content served
