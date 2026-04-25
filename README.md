# aws-security-monitoring-lab

A reference implementation for automated AWS threat detection and incident notification, leveraging Amazon GuardDuty, Amazon EventBridge, and Amazon SNS to establish a scalable, event-driven security alerting pipeline.

---

## Overview

**DofinService** is a global healthcare organization that recently migrated key systems to AWS. With manual security monitoring becoming unscalable, this lab walks through implementing an automated threat detection and notification pipeline.

**You will build:**

```
GuardDuty Finding → EventBridge Rule → SNS Topic → Email Notification
```

---

## Prerequisites

- An AWS account with console access
- A valid email address you can check during the lab
- Region: **us-east-1 (N. Virginia)**

---

## Architecture

```
┌─────────────────┐     ┌──────────────────────┐     ┌───────────────┐     ┌─────────────┐
│  Amazon         │────▶│  Amazon EventBridge   │────▶│  Amazon SNS   │────▶│  Email      │
│  GuardDuty      │     │  Rule: SecurityRule1  │     │  security-alerts│     │  Subscriber │
└─────────────────┘     └──────────────────────┘     └───────────────┘     └─────────────┘
```

---

## Step 1 — Create an SNS Topic

1. In the AWS Console search bar, enter **SNS** and select **Simple Notification Service**.
2. In the **Create topic** field (top right), enter `security-alerts` and click **Next step**.
3. Under **Display name**, enter `Security Alerts Topic`.
4. Expand **Access policy** and set:
   - **Publishers** → `Everyone`
   - **Subscribers** → `Everyone`
5. Click **Create topic**.

---

## Step 2 — Add an Email Subscriber

1. In the left nav, select **Subscriptions** → **Create subscription**.
2. Set the following:
   - **Topic ARN** → select `security-alerts`
   - **Protocol** → `Email`
   - **Endpoint** → enter your email address
3. Click **Create subscription**.
4. Check your inbox for a **Subscription Confirmation** email and click the confirmation link.
5. Back in the console, refresh — the status should show **Confirmed**.

> ⏱️ Confirmation emails can take up to 15 minutes to arrive.

---

## Step 3 — Create an EventBridge Rule

### Define the Rule

1. Search for **EventBridge** in the console and select **Amazon EventBridge**.
2. Under **Get started**, ensure **EventBridge Rule** is selected and click **Create rule**.
3. Set:
   - **Name:** `SecurityRule1`
   - **Description:** `AWS Security Monitoring Rule for Amazon GuardDuty Integration`
   - **Event bus:** `default`
4. Click **Next**.

### Build the Event Pattern

5. Set:
   - **Event source:** `AWS events or EventBridge partner events`
   - **Creation method:** `Use pattern form`
   - **AWS service:** `GuardDuty`
   - **Event type:** `GuardDuty Finding`
6. Click **Edit pattern** and replace the pattern with:

```json
{
  "source": ["aws.guardduty"],
  "detail-type": ["GuardDuty Finding"],
  "detail": {
    "type": ["Policy:IAMUser/RootCredentialUsage"]
  }
}
```

7. Click **Next**.

### Configure the Target

8. Set **Select a target** → `SNS topic`, then choose `security-alerts`.
9. Expand **Additional settings** → set **Configure target input** → `Input transformer`.
10. Click **Configure input transformer** and enter the following:

**Input path:**
```json
{
  "Account_ID": "$.detail.accountId",
  "Finding_ID": "$.detail.id",
  "Finding_Type": "$.detail.type",
  "Finding_description": "$.detail.description",
  "region": "$.region",
  "severity": "$.detail.severity"
}
```

**Template:**
```
"AWS <Account_ID> has a new GuardDuty finding with a severity of <severity>. The GuardDuty finding type is <Finding_Type> and has been generated from the <region> Region."

"Finding Description:"
"<Finding_description>. "

"For more details, open the GuardDuty console at https://console.aws.amazon.com/guardduty/home?region=<region>#/findings?search=id=<Finding_ID>"
```

11. Click **Confirm** → **Next** → **Next** → **Create rule**.

---

## Step 4 — Enable Amazon GuardDuty

1. Search for **GuardDuty** in the console.
2. Click **Get Started** → **Enable GuardDuty**.

---

## Step 5 — Generate Sample Findings

1. In the left nav, select **Findings** — it should be empty.
2. Go to **Settings** → click **Generate sample findings**.
3. Return to **Findings** — you should now see several entries.
4. Use the **Filter findings** bar:
   - Field: `Finding type`
   - Operator: `Finding type =`
   - Value: `Policy:IAMUser/RootCredentialUsage`
5. Click the **[SAMPLE] The API GeneratedFindingAPIName** result to view its details.

---

## Step 6 — Verify the Email Notification

Check the inbox for your subscribed email address. You should receive a message like:

```
AWS 123456789012 has a new GuardDuty finding with a severity of 5.
The GuardDuty finding type is Policy:IAMUser/RootCredentialUsage
and has been generated from the us-east-1 Region.

Finding Description:
APIs commonly used to access credentials were invoked by the Root user...

For more details, open the GuardDuty console at https://...
```

> ⏱️ Emails may take **10–20 minutes** to arrive after generating findings. If no email arrives, generate another batch of sample findings and wait again.

### Confirm the Rule Triggered

1. Navigate back to **Amazon EventBridge** → **Rules**.
2. Select **SecurityRule1** → open the **Monitoring** tab.
3. You should see activity in the **Invocations** and **Triggered Rules** charts.

---

## What Was Built

| Component | Name | Purpose |
|-----------|------|---------|
| SNS Topic | `security-alerts` | Routes finding alerts to subscribers |
| SNS Subscription | Email endpoint | Delivers notifications to your inbox |
| EventBridge Rule | `SecurityRule1` | Filters for `RootCredentialUsage` findings |
| GuardDuty | — | Monitors AWS accounts for threats |

---

## Key Concepts

**Amazon GuardDuty** is a managed threat detection service that continuously monitors for malicious activity and unauthorized behavior across your AWS accounts, workloads, and data.

**Amazon EventBridge** acts as the event router — it listens for GuardDuty findings that match your rule pattern and forwards them to the SNS topic.

**Input Transformer** lets you reshape the raw EventBridge event into a human-readable email body before it reaches subscribers.

---

## Cleanup

To avoid ongoing charges, disable or clean up the following after completing the lab:

- [ ] Disable GuardDuty: **GuardDuty → Settings → Suspend/Disable**
- [ ] Delete the EventBridge rule: `SecurityRule1`
- [ ] Delete the SNS subscription and topic: `security-alerts`

---

## GitHub CLI — Repository Setup

Use the [GitHub CLI](https://cli.github.com/) to create and manage this repository from your terminal.

### 1. Install & Authenticate

```bash
# macOS
brew install gh

# Windows
winget install --id GitHub.cli

# Linux
sudo apt install gh   # Debian/Ubuntu

# Authenticate
gh auth login
```

### 2. Create the Repository

```bash
gh repo create aws-security-monitoring-lab \
  --description "Automated AWS threat detection using GuardDuty, EventBridge, and SNS" \
  --public \
  --clone
```

> Use `--private` instead of `--public` if this is for internal use only.

### 3. Initialize and Push

```bash
cd aws-security-monitoring-lab

# Add your README
cp /path/to/guardduty-lab.md README.md

git init
git add README.md
git commit -m "Initial commit: GuardDuty security monitoring lab"
git branch -M main
gh repo set-default
git push -u origin main
```

### 4. Useful GitHub CLI Commands

```bash
# View the repo in browser
gh repo view --web

# Clone an existing copy
gh repo clone aws-security-monitoring-lab

# Create an issue
gh issue create --title "Bug: EventBridge rule not triggering" --body "Describe the issue here"

# Open a pull request
gh pr create --title "Update GuardDuty filter pattern" --body "Details here"

# Check repo status
gh repo view
```

---

## License

This lab guide is provided for educational purposes.
