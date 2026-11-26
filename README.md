SWYNEX Monitoring and Cost Awareness
## Project Overview

This project demonstrates fundamental cloud monitoring,
status verification, alert management, cost awareness,
and security best practices.

The deployed website was tested using Chrome Developer
Tools, and an HTTP 200 OK response was observed.

**Project Type:** Cloud Computing Internship Task

**Organization:** SWYNEX Technologies

**Documentation:** GitHub

1. Introduction

This project focuses on basic cloud monitoring, cost awareness, and security best practices. The objective is to understand how to monitor cloud resources, identify problems, control expenses, and protect cloud infrastructure.

2. Monitoring and Status Checks

Monitoring helps administrators check the health and performance of cloud resources.

The following monitoring activities are considered:

- Website availability checks.
- Server running status.
- CPU utilization monitoring.
- Memory usage monitoring.
- Application error log checking.
- HTTP response status checking.

Sample Status Check

Monitoring Item| Expected Status
Website| Accessible
Server| Running
CPU Usage| Below 80%
Memory Usage| Normal
HTTP Status| 200 OK
Error Logs| No critical errors

3. Sample Log Documentation

Logs help identify application errors and server problems.

Example:

2026-11-26 10:00:00 - Server Started Successfully
2026-11-26 10:05:00 - Website Status: 200 OK
2026-11-26 10:10:00 - CPU Usage: 45%
2026-11-26 10:15:00 - Memory Usage: Normal
2026-11-26 10:20:00 - No Critical Errors Found

These are illustrative sample logs, not collected live server records.

4. Simple Alert Idea

Alerts notify administrators when cloud resources experience unusual conditions.

Example: CPU Usage Alert

- Alert Name: High CPU Usage
- Condition: CPU utilization exceeds 80%.
- Severity: Warning
- Recommended Action: Check running processes and reduce unnecessary workload.

This alert idea can help administrators identify performance problems early.

5. Cost Awareness Checklist

Cloud cost optimization helps avoid unnecessary expenses.

- Stop unused virtual machines.
- Delete unnecessary cloud resources.
- Monitor storage consumption.
- Set monthly spending budgets.
- Review network data transfer costs.
- Choose suitable resource sizes.
- Regularly review cloud billing reports.

6. Security and Access Control Checklist

Security protects cloud resources from unauthorized access.

- Use IAM roles and permissions.
- Enable Multi-Factor Authentication (MFA).
- Create strong passwords.
- Follow the principle of least privilege.
- Protect secret keys and access credentials.
- Review user permissions regularly.
- Avoid sharing account credentials.

7. Benefits

- Improves cloud resource monitoring.
- Helps identify performance problems.
- Reduces unnecessary cloud expenses.
- Improves access control.
- Supports better cloud security.
- Encourages efficient resource management.

8. Conclusion

This task explains basic cloud monitoring, status checks, alert ideas, cost optimization, and security best practices. These practices help maintain reliable, secure, and cost-effective cloud deployments.

9. Tools and Technologies

- Cloud Computing
- AWS Monitoring Concepts
- Amazon CloudWatch Concepts
- AWS IAM Concepts
- GitHub
- Markdown Documentation
## 11. Live Website Status Check

The deployed Cloud Portfolio website was tested using Google Chrome Developer Tools (Network tab).

### Actual Test Results

| Monitoring Item | Actual Result |
|---|---|
| Website Availability | Accessible |
| HTTP Status Code | 200 OK |
| Request Type | Document |
| Response Time | Approximately 383 ms |
| Browser Cache | Disabled during test |

### Observation

The website returned HTTP 200 OK, confirming that the browser successfully received the requested webpage.

A previous request returned HTTP 304 (Not Modified), which is a normal cache-related response.

### Testing Tool
- Google Chrome
- Chrome Developer Tools
- Network Monitoring
- GitHub Pages
- ## 12. Alert Management

Alerts help administrators identify problems in cloud resources.

### Simple Alert Ideas

1. Website Down Alert:
   Generate an alert when the website becomes unavailable.

2. High CPU Usage Alert:
   Generate an alert when CPU usage exceeds 80%.

3. High Memory Usage Alert:
   Generate an alert when memory usage exceeds 85%.

4. Server Error Alert:
   Monitor HTTP 500 errors and notify the administrator.

### Alert Notification Method

Email notifications can be used to inform administrators about important problems.

### Monitoring Tool
- Amazon CloudWatch (concept)
- Website HTTP status monitoring
- Email notifications## 13. Cloud Cost Optimization

Cloud cost optimization helps reduce unnecessary expenses.

### Cost Optimization Checklist

- Use only the required cloud resources.
- Stop unused virtual machines.
- Monitor storage usage.
- Delete unnecessary resources.
- Set monthly budget alerts.
- Review cloud billing regularly.
- Select suitable instance sizes.

### Benefits

- Reduces cloud expenses.
- Avoids unnecessary resource usage.
- Improves resource management.## 14. Security and Access-Control Checklist

Security is important for protecting cloud infrastructure.

### Security Checklist

- Use strong passwords.
- Enable multi-factor authentication.
- Follow the principle of least privilege.
- Use AWS IAM roles and policies.
- Avoid sharing account credentials.
- Restrict unnecessary network access.
- Review user permissions regularly.
- Protect sensitive information.

### Conclusion

Monitoring, cost optimization and security practices help maintain reliable, secure and cost-effective cloud infrastructure.
- Helps maintain budget control.
-## 15. Cloud Monitoring Architecture

The architecture represents the monitoring process
for a cloud-based application.

### Architecture Components

1. Users access the cloud application.
2. The application provides services through the internet.
3. Monitoring checks website availability and resource status.
4. Alerts notify administrators about possible issues.
5. Cost control helps monitor cloud expenses.
6. Security controls protect cloud resources.

### Architecture Tools

- Amazon CloudWatch
- AWS IAM
- AWS Budgets
- GitHub Documentation

Note: This architecture is a conceptual
representation for learning purposes.
-
