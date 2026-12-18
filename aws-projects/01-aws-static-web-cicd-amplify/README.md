# Lab 01: Secure Static Web Hosting & CI/CD Pipeline

This laboratory demonstrates the deployment of a secure, automated static website using Amazon Web Services (AWS). The project transitions from a manual Amazon S3 static hosting setup to a fully automated CI/CD pipeline with AWS Amplify, prioritizing encryption in transit, least-privilege access, and resource lifecycle management.

## 🛠️ Tech Stack & Services
- **Storage:** Amazon S3 (Simple Storage Service)
- **Automation:** AWS Amplify (Continuous Deployment & Managed HTTPS)
- **Security:** S3 Bucket Policies (IAM JSON syntax), SSL/TLS (HTTPS)
- **Version Control:** GitHub

## 📂 Laboratory Roadmap

### Phase 1: Infrastructure Setup (S3)
Initial hosting configuration by creating an S3 Bucket and enabling Static Website Hosting.
- **Key Action:** Uploading core files (`index.html`, CSS, assets) and defining the index document.
- **Evidence:** [`./screenshots/01-s3-bucket-configuration`](./screenshots/01-s3-bucket-configuration)

### Phase 2: Access Control (S3 Bucket Policy)
Implementing a resource-based security layer through an S3 Bucket Policy to control public read access.
- **Key Action:** Applying a JSON policy for `s3:GetObject` permissions, following the principle of least privilege.
- **Evidence:** [`./screenshots/02-iam-bucket-policy-json`](./screenshots/02-iam-bucket-policy-json)

### Phase 3: CI/CD Pipeline Integration
Connecting the GitHub repository to AWS Amplify to automate the deployment workflow.
- **Key Action:** Configuring build settings so every `git push` triggers an automatic update.
- **Evidence:** [`./screenshots/03-amplify-github-connection`](./screenshots/03-amplify-github-connection)

### Phase 4: Automated Deployment & Verification
Executing the build process where AWS Amplify provisions, builds, and deploys the application.
- **Key Action:** Monitoring the deployment status until the "Rocket" 🚀 icon confirms success.
- **Evidence:** [`./screenshots/04-amplify-deployment-rocket`](./screenshots/04-amplify-deployment-rocket)

### Phase 5: Security Verification (SSL/TLS)
Validating that the website is served over a secure connection. Unlike direct S3 static website endpoints (HTTP only), AWS Amplify provisions and manages the SSL/TLS certificate automatically.
- **Key Action:** Verifying the HTTPS certificate and ensuring data encryption in transit.
- **Evidence:** [`./screenshots/05-https-ssl-verification`](./screenshots/05-https-ssl-verification)

### Phase 6: Emptying the S3 Bucket (FinOps)
Preparing temporary storage resources for decommissioning by removing all stored objects.
- **Key Action:** Emptying the S3 Bucket prior to deletion after successful testing.
- **Evidence:** [`./screenshots/06-s3-empty-bucket-action`](./screenshots/06-s3-empty-bucket-action)

### Phase 7: Resource Cleanup & Decommissioning (FinOps)
Properly deleting unused cloud resources to prevent unnecessary costs and maintain environment hygiene.
- **Key Action:** Deleting the S3 Bucket and decommissioning the Amplify App.
- **Evidence:** [`./screenshots/07-s3-bucket-deletion-confirm`](./screenshots/07-s3-bucket-deletion-confirm)

> 📂 **Note:** Full step-by-step visual evidence for each phase is available in the [`/screenshots`](./screenshots) folder.

## 🛡️ Cybersecurity & Cloud Insights
1. **Automation over Manual Tasks:** Moving from manual S3 uploads to Amplify CI/CD reduces human error in deployments.
2. **Encryption in Transit:** Shifting from S3 HTTP website hosting to Amplify HTTPS ensures user traffic is protected against interception.
3. **Cost Awareness (FinOps):** Documenting both the bucket emptying and deletion phases demonstrates a disciplined approach to Cloud Economics.