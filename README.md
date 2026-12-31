# CI/CD Pipeline Using Jenkins, GitHub and AWS CloudWatch Monitoring

![Project Architecture](architecture.png)

## Project Overview

This project demonstrates a basic CI/CD workflow using GitHub, Jenkins and AWS EC2. When application code is pushed to GitHub, a webhook notifies Jenkins. Jenkins checks out the repository, installs the required dependencies, runs automated tests with pytest, and deploys the updated Flask application to an Amazon EC2 instance over SSH.

Amazon CloudWatch is used to monitor the EC2 instance's CPU utilization through a metric graph, dashboard and an alarm configured with an 80% threshold.

## Architecture

The architecture diagram above shows the workflow:

1. A developer pushes code to the GitHub repository.
2. The GitHub webhook notifies Jenkins.
3. Jenkins checks out the source code.
4. Jenkins installs the application dependencies.
5. Jenkins runs the application test.
6. If the pipeline succeeds, Jenkins connects to EC2 over SSH, updates the application code and restarts the Flask systemd service.
7. CloudWatch monitors the EC2 CPU utilization and displays it on a dashboard. A CPU alarm is configured for usage greater than 80%.

## Technologies Used

- **GitHub** – Source-code repository and webhook
- **Jenkins** – CI/CD pipeline automation
- **Python and Flask** – Simple web application
- **pytest** – Automated application test
- **AWS EC2** – Hosts the Flask application
- **Amazon CloudWatch** – CPU metrics, dashboard and alarm
- **Linux systemd** – Runs the Flask application as a service
- **SSH** – Secure connection from Jenkins to EC2

## CI/CD Pipeline Stages

The Jenkins pipeline contains these stages:

| Stage | Purpose |
|---|---|
| Checkout | Retrieves the latest source code from GitHub |
| Install Dependencies | Installs packages listed in `requirements.txt` |
| Test | Runs pytest to check the application |
| Deploy to EC2 | Updates the application on EC2 and restarts the Flask service |
| Build Complete | Confirms the pipeline reached the final stage |

The application test checks that the Flask home route returns HTTP status code `200`.

## Deployment on AWS EC2

The Flask application is hosted on an Amazon Linux EC2 instance. The application listens on port `5000` and is managed by a systemd service named `flaskapp`.

After a successful test stage, Jenkins uses SSH to connect to the EC2 instance, fetches the latest GitHub changes, updates the working directory and restarts the service.

## CloudWatch Monitoring

CloudWatch was configured to monitor the EC2 instance's `CPUUtilization` metric.

- **Namespace:** `AWS/EC2`
- **Metric:** `CPUUtilization`
- **Statistic:** Average
- **Period:** 5 minutes
- **Alarm condition:** CPU utilization greater than 80%
- **Alarm name:** `Jenkins-EC2-High-CPU-Alarm`

The alarm reached the `OK` state after CloudWatch received sufficient metric data. The CPU graph showed a brief increase to approximately 8.14%, followed by low utilization. The alarm was configured but an actual transition to `In alarm` was not forced or demonstrated.

> This project monitors CPU utilization only. Memory and disk utilization metrics were not configured.

## Project Screenshots

### 1. Jenkins Pipeline – Successful Console Output

![Jenkins successful console output](screenshots/jenkins-successful-console-output.png)

### 2. Jenkinsfile – Pipeline Definition

![Jenkinsfile in VS Code](screenshots/jenkinsfile-in-vscode.png)

### 3. GitHub Webhook

![GitHub webhook](screenshots/github-webhook.png)

### 4. GitHub Repository

![GitHub repository](screenshots/github-repository.png)

### 5. EC2 Instance

![EC2 instance details](screenshots/ec2-instance-details.png)

### 6. Flask Application Running

![Flask application](screenshots/flask-application-running.png)

### 7. CloudWatch CPU Metric

![CloudWatch CPU metric](screenshots/cloudwatch-cpu-metric.png)

### 8. CloudWatch CPU Graph Detail

![CloudWatch CPU graph detail](screenshots/cloudwatch-cpu-graph-detail.png)

### 9. CloudWatch Dashboard

![CloudWatch dashboard](screenshots/cloudwatch-dashboard.png)

### 10. CloudWatch CPU Alarm

![CloudWatch CPU alarm](screenshots/cloudwatch-cpu-alarm-ok.png)

## Troubleshooting Notes

### 1. Jenkins could not find Python

**Problem:** The Jenkins Windows service could not find Python using the normal command because Python was not available in the service's PATH.

**Resolution:** The pipeline was updated to use the full path to the Python executable for dependency installation and pytest.

### 2. SSH deployment failed because of private-key permissions

**Problem:** Windows OpenSSH rejected the temporary SSH private-key file because its permissions were too broad.

**Resolution:** The Jenkins pipeline used `icacls` to remove inherited permissions and grant read access to the required Windows service and administrator accounts. The next deployment completed successfully.

### 3. CloudWatch alarm initially showed Insufficient data

**Problem:** Immediately after creation, the alarm did not yet have enough metric data to determine its state.

**Resolution:** After CloudWatch received sufficient CPU metric data, the alarm changed to `OK`. The configured threshold remained 80%.

## Key Learning Outcomes

- Configured a GitHub webhook to trigger Jenkins.
- Created a Jenkins pipeline using a `Jenkinsfile`.
- Automated dependency installation and application testing.
- Deployed application updates to EC2 through SSH.
- Managed a Flask application using systemd.
- Monitored EC2 CPU utilization using CloudWatch.
- Created a CloudWatch dashboard and CPU alarm.

## Project Status

The CI/CD pipeline, EC2 deployment and CloudWatch monitoring configuration were completed and verified. The EC2 instance was stopped after testing to reduce compute costs. The AWS resources may be recreated when another live demonstration is needed.
