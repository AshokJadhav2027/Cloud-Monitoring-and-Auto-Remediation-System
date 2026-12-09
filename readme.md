<div align="center">

# Monitoring and Auto-Remediation System (AWS)

**An event-driven system that detects, classifies, and fixes infrastructure issues automatically.**

![AWS SAM](https://img.shields.io/badge/AWS-SAM-FF9900?logo=amazonaws&logoColor=white)
![Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![EventBridge](https://img.shields.io/badge/Amazon-EventBridge-E7157B)
![DynamoDB](https://img.shields.io/badge/Amazon-DynamoDB-4053D6?logo=amazondynamodb&logoColor=white)

![Architecture](docs/architectureflow.png)

</div>

---

## Table of Contents

- [Overview](#overview)
- [Key Highlights](#key-highlights)
- [Tech Stack](#tech-stack)
- [How It Works](#how-it-works)
- [Incident Handling Logic](#incident-handling-logic)
- [Design Decisions](#design-decisions)
- [Screenshots](#screenshots)
- [Frontend Deployment](#frontend-deployment)
- [Deployment](#deployment)
- [Testing](#testing)
- [Roadmap](#roadmap)
- [Author](#author)

---

## Overview

This is an event-driven cloud monitoring system built on AWS. It watches infrastructure metrics, decides what kind of incident has occurred, and applies the right fix without manual intervention. Monitoring, decision-making, and remediation run as one automated workflow.

## Key Highlights

| Area | What it does |
|------|--------------|
| **Architecture** | Event-driven: CloudWatch, EventBridge, then Lambda |
| **Detection and fix** | Automated incident detection and remediation |
| **Decision engine** | Classifies incidents and applies cooldown logic |
| **Scaling** | Auto Scaling integration, so no unnecessary actions are taken |
| **Tracking** | Incident logs stored in DynamoDB |
| **Alerting** | SNS email alerts with duplicate suppression |
| **Infrastructure as Code** | Fully deployed with AWS SAM |
| **Frontend** | Automated deployment via S3, EC2 User Data, and a script |

## Tech Stack

| Category | Tools |
|----------|-------|
| IaC | AWS SAM (CloudFormation) |
| Compute | AWS Lambda (Python), Amazon EC2, Auto Scaling Group |
| Networking | Application Load Balancer |
| Observability | CloudWatch (metrics, alarms, dashboard) |
| Eventing and data | EventBridge, DynamoDB, SNS |
| Storage | Amazon S3 (frontend files) |

## How It Works

```mermaid
flowchart TD
    A[CloudWatch Alarm] --> B[EventBridge]
    B --> C[Decision Lambda]
    C -->|action required| D[Remediation Lambda]
    D --> E[EC2 action<br/>Reboot / Stop / Scale via ASG]
    C --> F[(DynamoDB logs)]
    D --> F
    C --> G[SNS notification]
```

**Live demo flow**

1. Trigger a CPU spike or an instance status failure.
2. The CloudWatch alarm moves to the ALARM state.
3. EventBridge invokes the Decision Lambda.
4. The incident is classified as HIGH_CPU or STATUS_CHECK_FAILED.
5. Remediation runs if needed.
6. An SNS alert is sent.
7. The event is logged in DynamoDB.

## Incident Handling Logic

| Incident type | Action | Reason |
|---------------|--------|--------|
| `HIGH_CPU` | `SCALE_MANAGED_BY_ASG` | The Auto Scaling Group handles the load |
| `STATUS_CHECK_FAILED` | `REBOOT` | The instance is unhealthy |
| `LOW_UTILIZATION` | `STOP` | Cost optimization |

## Design Decisions

| Decision | Why |
|----------|-----|
| **Separation of concerns** | Scaling belongs to the ASG and remediation belongs to Lambda |
| **Cooldown mechanism** | Prevents alert spam and repeated actions |
| **Dynamic instance targeting** | No hardcoded IDs; the instance is resolved from the ASG at runtime |

## Screenshots

<table>
  <tr>
    <td align="center"><b>Monitoring Dashboard</b><br><img src="docs/CLOUD-MONITORING-DASHBOARD.png" width="400"></td>
    <td align="center"><b>SNS Alerts</b><br><img src="docs/sns-email.png" width="400"></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><b>Decision Engine Logs</b><br><img src="docs/logs.png" width="600"></td>
  </tr>
</table>

## Frontend Deployment

The frontend uses a hybrid approach: files are stored in S3, pulled by EC2 through User Data, and served by Apache behind the ALB.

**Update flow:** update the frontend, sync to S3, a new instance launches, pulls the files, and goes live.

```bash
aws s3 sync frontend/ s3://<your-bucket-name>
```

## Deployment

| Step | Command |
|------|---------|
| Build | `sam build` |
| First deploy | `sam deploy --guided` |
| Later deploys | `sam deploy` |
| Full automation | `.\deploy.ps1` |

## Testing

Use the provided test events: `high_cpu_alarm.json` and `status_check_failed_alarm.json`.

| Scenario | Expected behavior |
|----------|-------------------|
| High CPU | The ASG scales out |
| Status check failure | A reboot is triggered |
| Duplicate alerts | Suppressed |

## Roadmap

- [ ] AI-based decision engine
- [ ] CloudFront and S3 frontend hosting
- [ ] Slack / webhook alerts
- [ ] Multi-region deployment
- [ ] Predictive scaling

## Skills Demonstrated

System design, automation, cost optimization, observability, and reliability engineering.

## Author

**Ashok Jadhav** | Junior Cloud Engineer
[GitHub](https://github.com/Ashokjadhav2027) | [LinkedIn](https://www.linkedin.com/in/AshokJadhav)
