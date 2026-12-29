
# Lab 01: AWS Account Hardening, IAM & Billing Alerts

## Objective
Secure a brand-new AWS account following AWS Well-Architected security and cost-optimization best practices before deploying any workloads.

## Services Used
* **AWS IAM** (Users, Policies, MFA)
* **Amazon CloudWatch** (Billing Alarms in `us-east-1`)
* **Amazon SNS** (Email Notifications)
* **AWS Billing and Cost Management**

## What I Built & Verified
1. **Locked Down Root Account:** Enabled Multi-Factor Authentication (MFA) via an authenticator app on the Root user to eliminate single-factor sign-in risk.
2. **Created Least-Privilege Daily Admin:** Provisioned a dedicated IAM Admin user with `AdministratorAccess` so the Root account is no longer used for daily console work.
3. **Enabled IAM Billing Access:** Activated *IAM User and Role Access to Billing Information* from the Root account and verified the IAM Admin user can access the Bills dashboard.
4. **Configured Proactive Cost Monitoring:** Enabled CloudWatch Billing Alerts, switched to `us-east-1`, created a `$1.00 USD` `EstimatedCharges` alarm (`Billing-Alert-1-USD`), and confirmed an Amazon SNS email subscription.
5. **Verified $0.00 Balance:** Audited running resources globally via EC2 Global View and confirmed an Estimated Grand Total of `$0.00 USD` after Free Tier credits.
<img width="1494" height="713" alt="Screenshot 2026-12-29 125942" src="https://github.com/user-attachments/assets/db5288b0-1207-4918-aec9-112e498bae03" />
## Key Takeaway
Even users with `AdministratorAccess` are denied access to AWS Billing pages until the Root account explicitly enables IAM billing access, and billing metrics in CloudWatch must always be monitored in `us-east-1`.
