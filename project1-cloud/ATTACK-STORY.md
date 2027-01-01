# Project 1: the attack I'm reproducing

**Model: the Capital One breach (2019).** Chosen because it's the canonical cloud SSRF breach and it extends the SSRF lab I just did into the cloud.

## The five-sentence story

1. An attacker found an SSRF bug in a web app running on an EC2 server (in the real case, a misconfigured WAF).
2. They pointed the SSRF at the EC2 instance metadata service, the internal-only address that hands a server its own temporary AWS credentials.
3. The server fetched its own credentials and handed them to the attacker.
4. Because the server's IAM role was over-privileged, those credentials could read an S3 bucket full of data they should never have reached.
5. The attacker used the stolen credentials to list and download the bucket.

## What my small version needs

- One EC2 server with an SSRF bug
- An over-permissioned IAM role on that server
- One S3 bucket with a dummy "sensitive" file

## The loop for the week

- **Attack:** SSRF to metadata to credentials to S3
- **Detect:** the stolen credentials' API calls appear in CloudTrail
- **Fix:** scope the role down, require IMDSv2
