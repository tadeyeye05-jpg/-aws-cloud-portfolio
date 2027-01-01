# AWS Cloud Portfolio

A collection of hands-on AWS cloud projects documenting my journey towards becoming an AWS Solutions Architect.

## Project 01: Static Website Hosting on AWS

**Status:** Deployed successfully

### Project Overview
Built and deployed a static portfolio website using Amazon S3 and Amazon CloudFront.

The project demonstrates how to host website files securely in AWS and deliver content through a global content delivery network.

### AWS Services Used
- **Amazon S3:** Stores the website files.
- **Amazon CloudFront:** Distributes website content to visitors.
- **Origin Access Control (OAC):** Allows CloudFront to access the private S3 bucket securely.
- **AWS IAM / Bucket Policy:** Controls access to the S3 origin.

### Architecture
Visitor → Amazon CloudFront → Origin Access Control → Private Amazon S3 Bucket

### Key Skills Practised
- Creating and configuring an S3 bucket.
- Uploading website files to S3.
- Creating a CloudFront distribution.
- Configuring Origin Access Control.
- Applying a bucket policy.
- Configuring a default root object.
- Deploying and testing a live website.

### Live Website
[View my website](https://d7wkrd5h408n1.cloudfront.net/)

### What I Learned
I learned how Amazon S3 and CloudFront work together to deliver a static website while keeping the S3 bucket private.

More projects coming soon.