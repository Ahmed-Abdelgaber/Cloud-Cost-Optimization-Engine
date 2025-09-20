# Cloud Cost Optimization & Remediation Engine (C.O.R.E.)

A cloud-native, event-driven platform built to autonomously detect, analyze, and remediate anomalous cloud spending in real-time. C.O.R.E. demonstrates advanced patterns in distributed systems, workflow orchestration, and cloud infrastructure management.

## 🚀 Overview

C.O.R.E. is a showcase project designed to tackle a critical business problem: unexpected cloud cost overruns. It listens to cost alert events, performs deep analysis using cloud provider APIs, and executes a sophisticated, conditional remediation workflow. It is built to be resilient, scalable, and observable.

## ✨ Features

- **Real-time Cost Alerting:** Reacts instantly to CloudWatch billing alarms via Kafka.
- **Intelligent Analysis:** Uses AWS Cost Explorer API to diagnose the root cause of spending spikes (e.g., specific service, region, or resource).
- **Conditional Orchestration:** Employs Temporal workflows to make runtime decisions on remediation paths.
- **Human-in-the-Loop:** Integrates with Slack/SNS to request approval for critical actions, ensuring safety.
- **Automated Remediation:** Executes targeted actions such as terminating non-production EC2 instances, scaling down RDS clusters, or deleting old snapshots.
- **Auditing & Reporting:** Generates detailed reports for every action and stores them in S3 for compliance and review.
- **Resilient by Design:** The entire process is durable and survives component failures thanks to Temporal.

## 🛠️ Technology Stack

| Component                  | Technology                        | Rationale                                                                                    |
| :------------------------- | :-------------------------------- | :------------------------------------------------------------------------------------------- |
| **Core Language**          | **Golang**                        | Performance, concurrency model, and excellent SDK support for both Temporal and AWS.         |
| **Workflow Orchestration** | **Temporal**                      | Superior "workflow-as-code" model and fault-tolerant execution for long-running processes.   |
| **Event Streaming**        | **Apache Kafka**                  | Decouples event producers from consumers, ensuring durability and scalability.               |
| **Cloud Provider**         | **AWS**                           | Leverages native services (Cost Explorer, S3, SNS, Lambda) for a deeply integrated solution. |
| **Infrastructure as Code** | **Terraform** / **CDK**           | Defines and provisions all cloud resources in a reproducible way.                            |
| **Monitoring**             | **OpenTelemetry**, **Prometheus** | Provides end-to-end tracing and metrics for observability.                                   |

## 📋 Prerequisites

- **Go 1.21+**
- **Temporalite** (local Temporal server) or a **Temporal Cluster**
- **Docker** (for running Kafka locally via `docker-compose`)
- **Terraform** or **AWS CDK**
- **AWS Account** with appropriate permissions (Cost Explorer, EC2, S3, SNS, Lambda)

## 🏗️ Architecture & Data Flow

![C O R E Architecture Diagram](docs/architecture.png)

1.  An **AWS CloudWatch Billing Alarm** is triggered.
2.  **AWS EventBridge** captures the alarm and invokes a **Lambda function** (written in Go).
3.  The Lambda function enriches the event and publishes it to a **Kafka** topic (`cost-alerts`).
4.  A **Temporal Worker** (Go application) consumes the Kafka message and starts a new **Temporal Workflow**.
5.  The Workflow orchestrates the following activities:
    - `AnalyzeCostEvent`: Fetches cost data from AWS Cost Explorer API.
    - `NotifyTeam`: Sends a Slack message and waits for human approval via Temporal Signals.
    - `ExecuteRemediation`: Performs the approved cloud remediation action using the AWS Go SDK.
    - `VerifyAndReport`: Verifies the action's effectiveness and stores an audit report in S3.

## 🚦 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/cloud-cost-optimization-engine.git
cd cloud-cost-optimization-engine
```
