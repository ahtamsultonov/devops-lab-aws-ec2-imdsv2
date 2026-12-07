# Submission

Fork URL: https://github.com/ahtamsultonov/devops-lab-aws-ec2-imdsv2 

## Files to commit

- [ ] `notes.md` with your commands and what you saw (optional)

## Questions

Answer in your own words. Where a question asks for output, paste it in a code block.

### Q1. Paste the command and the (redacted) output that fetched the role credentials from `169.254.169.254` with IMDSv1. Which three values did you get and what could you do with them from your laptop?

**Your answer:**
```bash
ubuntu@ip-172-31-12-43:~$ curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/
clippy-imds-role-akhtam 
ubuntu@ip-172-31-12-43:~$ curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/<role-name-from-the-line-above>                         curl -s http://169.254.169.254/latest/meta-data/iam/security-credentials/clippy-imds-role-akhtam
{
  "Code" : "Success",
  "LastUpdated" : "2026-12-07T14:51:44Z",
  "Type" : "AWS-HMAC",
  "AccessKeyId" : "REDACTED",
  "SecretAccessKey" : "REDACTED",
  "Token" : "REDACTED"
    "Expiration" : "2026-12-07T21:26:36Z" }
}
 ```

  I got three values: the AccessKeyId, the SecretAccessKey and the session Token. I exported them on my laptop (AWS_ACCESS_KEY_ID, AWS_SECRET_ACCESS_KEY, AWS_SESSION_TOKEN) and AWS treated me as the server: 
```bash
    aws sts get-caller-identity
 aws sts get-caller-identity
{
    "UserId": "AROAZ7YT7AEFFZTRGI25U:i-0c84fba0f4a6bcfba",
    "Account": "686699774218",
    "Arn": "arn:aws:sts::686699774218:assumed-role/clippy-imds-role-akhtam/i-0c84fba0f4a6bcfba"
}
```

aws s3 ls The credentials allowed me to list all buckets in the shared AWS account, including sensitive payroll, finance, and Terraform state buckets. With AmazonS3ReadOnlyAccess, I could also download their contents from anywhere in the world until the temporary credentials expired. If the role had AdministratorAccess, an attacker could potentially take control of the entire AWS account. After finishing, I removed the credentials from my environment variables and closed the terminal session.

### Q2. Paste the `aws ec2 modify-instance-metadata-options` you used and the failed request afterwards. What is different about an IMDSv2 request, and why does a simple SSRF bug usually fail against it?

**Your answer:**
```bash
aws ec2 modify-instance-metadata-options \
  --instance-id i-0c84fba0f4a6bcfba \
  --http-tokens required \
  --http-put-response-hop-limit 1 \
  --http-endpoint enabled 
        {
    "InstanceId": "i-0c84fba0f4a6bcfba",
    "InstanceMetadataOptions": {
        "State": "pending",
        "HttpTokens": "required",
        "HttpPutResponseHopLimit": 1,
        "HttpEndpoint": "enabled",
        "HttpProtocolIpv6": "disabled",
        "InstanceMetadataTags": "disabled"
        }
    }
```

I also detached AmazonS3ReadOnlyAccess from the role, so it has no permissions left:
```bash
aws iam detach-role-policy \
  --role-name clippy-imds-role-akhtam \
  --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
aws iam list-attached-role-policies \
  --role-name clippy-imds-role-akhtam
{
    "AttachedPolicies": []
}
```
Then, from inside the server, the old request fails and the IMDSv2 one still works:
```bash
ubuntu@ip-172-31-13-63:~$ curl -s -o /dev/null -w '%{http_code}\n' \
http://169.254.169.254/latest/meta-data/iam/security-credentials/
401
ubuntu@ip-172-31-13-63:~$ TOKEN=$(curl -s -X PUT http://169.254.169.254/latest/api/token \
  -H "X-aws-ec2-metadata-token-ttl-seconds: 60")
ubuntu@ip-172-31-13-63:~$ curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/iam/security-credentials/ 
clippy-imds-role-akhtam
```

IMDSv2 first needs a PUT request to get a temporary token. Then that token must be included in the GET request to access metadata. A simple SSRF attack usually cannot do this, so AWS rejects the request with a 401 error.
The hop limit of 1 adds extra protection by stopping metadata responses from reaching containers or proxies. AWS CLI and SDKs still work because they handle the token automatically.

### Q3. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.

**Your answer:**
```bash
Akhtam@AkhtamSultonov:~/devops-lab-aws-ec2-imdsv2$ ./verify.sh
Your handle (from your IAM user name): akhtam
== The server ==
PASS  one running server tagged lab=aws-ec2-imdsv2 and student=akhtam
PASS  IMDSv2 is REQUIRED (HttpTokens = required)
PASS  the hop limit is 1 (a container or a proxy one hop away cannot reach the metadata service)
PASS  the metadata service is still enabled (the role must keep working)
PASS  a role is attached through an instance profile
PASS  the role has no AWS managed policy (the broad AmazonS3ReadOnlyAccess is gone)
PASS  any permission it still has is narrow: no '*' in actions or resources (an empty policy is fine)
PASS  SSH (22) is allowed from one /32 address only
PASS  only ports 22 and 80 are open
== The attack, from inside the server ==
PASS  IMDSv1 (a plain GET, the way an SSRF bug makes it) is refused with 401
PASS  IMDSv2 (PUT for a token, then GET with the token) still works: 200
PASS  Clippy still answers on port 80

ALL CHECKS PASSED (12/12)
```

### Q4. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.

**Your answer:**
```bash
Akhtam@AkhtamSultonov:~/devops-lab-aws-ec2-imdsv2$ ./verify-teardown.sh
Checking account 686699774218, region us-east-1, handle akhtam
PASS  no running or stopped server tagged lab=aws-ec2-imdsv2 and student=akhtam
PASS  no security group clippy-imds-akhtam
PASS  no key pair clippy-imds-akhtam
PASS  no role or instance profile clippy-imds-role-akhtam
PASS  no clippy-imds.pem file left

TEARDOWN VERIFIED (5/5) in account 686699774218
```
