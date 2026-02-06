# Day 5 — AWS S3 + Bucket Policy + Versioning + Encryption + CloudFront

## Overview
This repo documents my Day 5 hands-on AWS labs focused on Amazon S3 and CloudFront.

### Topics Covered
- Amazon S3 bucket creation + object upload
- Bucket policy (public read) attempt for S3 static website hosting (lab scenario)
- S3 Versioning hands-on
- S3 Default Encryption (SSE-S3) hands-on
- CloudFront distribution with S3 origin using Origin Access Control (OAC)
- Troubleshooting: `404 NoSuchKey` (missing `index.html` / `error.html`) resolution

---

## Architecture
User → CloudFront (CDN) → S3 Bucket (private, accessed via OAC)

> For best practice, S3 remains private and CloudFront is granted read access using OAC.

---

## What I Built
A simple static website hosted in S3 and delivered globally using CloudFront.

---

## Labs Summary
1. Created S3 bucket and uploaded `index.html` + `error.html`
2. Enabled **S3 Versioning** and validated multiple object versions
3. Enabled **Default Encryption (SSE-S3)** and verified encryption on objects
4. Created **CloudFront distribution** with S3 origin and enabled **OAC**
5. Set CloudFront **Default root object** = `index.html`
6. Troubleshot and fixed `404 NoSuchKey` by ensuring objects exist at the correct key path and invalidating cache

---

## Repo Contents
- `/website` → Static site files (`index.html`, `error.html`)
- `/notes` → Step-by-step lab notes + troubleshooting notes
- `/notes/policies` → Sample policies (public website and CloudFront OAC approach)
- `/screenshots` → Optional evidence screenshots

---

## Cleanup (Cost Safety)
- Disabled and deleted CloudFront distribution (after testing)
- Removed S3 objects/versions and deleted the bucket
