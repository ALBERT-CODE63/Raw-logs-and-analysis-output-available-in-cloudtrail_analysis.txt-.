# AWS Suspicious Login & MFA Failure Investigation

## Project Overview
This project simulates a real-world scenario where a user experiences login issues after traveling abroad.  
Using **dummy AWS CloudTrail logs**, we investigated failed and successful console sign-ins, performed a **Root Cause Analysis (RCA)**, and proposed IAM security improvements.

---

## Scenario
- IAM user `test-user-travel` attempted to log in from multiple regions within a short time frame.  
- MFA challenges were triggered, resulting in a failed login followed by a successful login from another region.  
- The goal is to detect abnormal activity and identify the root cause of the login failure.

---

## Investigation
We analyzed the **dummy CloudTrail logs**:

| User | Time | Region | Source IP | Login Result | MFA Used |
|------|------|--------|-----------|--------------|----------|
| test-user-travel | 2025-11-12T09:34:22Z | us-east-1 | 196.201.217.45 | Failure | Yes |
| test-user-travel | 2025-11-12T10:10:03Z | eu-west-1 | 102.176.65.89 | Success | Yes |

**Observations:**
- Initial login failed from an unfamiliar region/IP.  
- Successful login followed shortly from another region.  
- Both logins used MFA, but the first attempt may have been blocked due to location/device anomaly.  
- Geographical anomaly indicates **impossible travel**, a common suspicious login indicator.

---

## Root Cause Analysis (5 Whys)

| Why | Finding |
|------|---------|
| Why did the login fail initially? | MFA challenge from new region/IP failed. |
| Why was the region unfamiliar? | User connected from abroad (unrecognized location). |
| Why was the login later successful? | MFA eventually verified from valid device. |
| Why did AWS not automatically handle this scenario? | No adaptive IAM policy for travel. |
| Why wasn’t such a policy in place? | IAM rules were not reviewed for traveling users. |

**Root Cause:** Lack of contextual access controls in IAM policies.

---

## Security Recommendations
1. Enforce MFA for all IAM users.  
2. Enable AWS GuardDuty to detect anomalous login activity.  
3. Apply IAM policy conditions to restrict login by IP range or region.  
4. Set up CloudTrail alerts for repeated failed logins.  
5. Educate users on MFA reset procedures and traveling logins.

---

## Files in this Repository
- `cloudtrail_analysis.txt` – raw sample logs and analysis output.  
- `AWS_Suspicious_Login_Investigation_Report.docx` – detailed editable report.  
- (Optional) `AWS_Suspicious_Login_Investigation_Report.pdf` – polished PDF version.

---

## Disclaimer
⚠️ **Note:** All CloudTrail data used in this project is **dummy/simulated data** created for safe demonstration purposes. This project does not use any real AWS account data.

---

## Key Takeaways
- Demonstrates investigative skills using AWS CloudTrail logs.  
- Shows ability to perform RCA and propose system improvements.  
- Highlights practical knowledge in IAM, MFA, and cloud security.
