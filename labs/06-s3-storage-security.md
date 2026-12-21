# Lab 06: S3 Storage & Security
- **Private Bucket & Encryption:** Created a globally unique bucket name in us-east-2, with block all public access turned ON (verified via XML accessdenied on direct object url). Default encryption used (SSE-S3), but would upgrade to SSE-KMS if CloudTrail audit logs and granular key permissions were needed.
- **Versioning & Recovery:** Deleting a verion adds a delete marker instead of erasing the data. Permanently deleting the delete marker restores the previous version.
- **HTTPS Only Bucket:** Deny Insecure Transport JSON block applied. With an explicit deny overriding any IAM Allow. {
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "DenyInsecureTransport",
      "Effect": "Deny",
      "Principal": "*",
      "Action": "s3:*",
      "Resource": [
        "arn:aws:s3:::lab06-s3-981616910917-us-east-2-an",
        "arn:aws:s3:::lab06-s3-981616910917-us-east-2-an/*"
      ],
      "Condition": {
        "Bool": {
           "aws:SecureTransport":"false"
        }
      }
    }
  ]
}
- **Lifecycle Cost Optimization:** Rule scoped to achrive/ transitioning to Standard-IA (30 days), Glacier Deep Archive (90 days), and expiring noncurrent versions (365 days).
- **Troubleshooting & Teardown:** Error with initial JSON policy syntax (stray colon in the condition line), also discovering AWS blocks deleting a versioned bucket until you completely empty it.