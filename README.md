# AWS Clickstream Data Analytics — AnyCompany Café

An AWS Academy Data Engineering project demonstrating an end-to-end, log-based clickstream analytics workflow: Apache access-log collection, JSON/geolocation enrichment, CloudWatch analysis, geographic dashboarding, and Amazon S3 backup.

> **Project context:** The activity analyzed was simulated in an AWS Academy lab environment. This repository documents the implementation and evidence captured during the lab; it is not a continuously running production service.

## Architecture

![AWS Clickstream architecture](architecture/aws-clickstream-architecture.pdf)

**Primary data flow**

`Website requests → Apache access logs → CloudWatch Logs (apache/access) → CloudWatch Logs Insights → CloudWatch Dashboard`

A geolocation-enriched copy of the log file, `access_log_geo.log`, was also uploaded to Amazon S3. The EC2 lab instance used the `CafeRole` IAM role for service permissions.

## AWS services and components

- **Amazon EC2 / AWS Cloud9:** AWS Academy lab environment hosting the café website.
- **Apache:** Web server generating access-log records.
- **CloudWatch Agent:** Collects and forwards the Apache access log.
- **Amazon CloudWatch Logs:** Stores events in the `apache/access` log group.
- **CloudWatch Logs Insights:** Queries simulated menu and order-processing requests.
- **CloudWatch Dashboard:** Saved dashboard named `cafe-dashboard`, documented as containing four geographic charts.
- **Amazon S3:** Stores the geolocation-enriched log object.
- **AWS IAM:** `CafeRole` supplies the EC2 lab instance with required permissions.

## Implementation summary

1. Hosted the AnyCompany Café website in the AWS Academy EC2 environment.
2. Generated Apache access logs from simulated website activity.
3. Configured the CloudWatch Agent to collect the Apache access-log file.
4. Sent structured JSON events to the `apache/access` CloudWatch log group.
5. Verified request and geolocation fields in CloudWatch log events.
6. Used CloudWatch Logs Insights to analyze menu-page and order-processing requests.
7. Created the `cafe-dashboard` geographic visualizations.
8. Uploaded `access_log_geo.log` to an Amazon S3 bucket.

## Reported results

| Measure | Result |
|---|---:|
| Menu request events | 49,777 |
| Order-processing request events | 37,262 |
| Order/menu event-count ratio | 74.86% |
| Estimated monthly AWS cost | $15.72 |
| Estimated annual AWS cost | $188.64 |

**Metric interpretation:** 74.86% is the ratio `37,262 ÷ 49,777` of matched request/event counts. It is not a unique-visitor conversion rate and does not establish that each order-processing request resulted in a completed purchase.

## CloudWatch dashboard

The project report documents four geographic visualizations:

- Cities with the most menu requests (pie chart)
- Cities with the most order-processing requests (pie chart)
- Regions with the most website requests (pie chart)
- Regions with the most order-processing requests (bar chart)

See [`screenshots/dashboard/`](screenshots/dashboard/) and the project reports in [`documentation/`](documentation/).

## Repository contents

```text
.
├── README.md
├── architecture/
│   └── aws-clickstream-architecture.pdf
├── documentation/
│   ├── updated-project-report.pdf
│   ├── updated-project-report-editable.docx
│   ├── final-project-report.pdf
│   ├── cost-estimate.pdf
│   ├── final-presentation.pdf
│   ├── presentation.pdf
│   └── phase-screenshots-report.pdf
├── screenshots/
│   ├── architecture/
│   ├── cloudwatch/
│   ├── cost/
│   ├── dashboard/
│   ├── ec2/
│   └── implementation/
├── configuration/
│   └── README.md
└── queries/
    └── README.md
```

The screenshots are grouped by the implementation area they evidence. The repository does not include the original large demo videos or the nested `aws.7z` archive.

## Cost estimate

The project's saved estimate was:

| AWS service | Estimated monthly cost |
|---|---:|
| Amazon EC2 | $15.18 |
| Amazon CloudWatch | $0.51 |
| Amazon S3 | $0.03 |
| **Total** | **$15.72** |

These are historical project estimates based on the selected region and usage assumptions, not current price quotes. Actual charges may differ, and taxes may not be included. See [`documentation/cost-estimate.pdf`](documentation/cost-estimate.pdf).

## Limitations

- Clickstream activity was simulated, not live customer traffic.
- Query results are request/event counts, not unique users or confirmed purchases.
- The available dashboard screenshot shows only the visible portion of the dashboard; the report documents four configured charts.
- AWS pricing is an estimate and depends on region, usage, configuration, and billing assumptions.
- This repository contains project documentation and evidence, not a reproducible infrastructure-as-code deployment.

## Future improvements

- Automate ingestion and processing of new access logs.
- Query S3 log data using Amazon Athena.
- Add privacy-aware session-level or unique-user metrics.
- Extend the dashboard with time-based trends and additional business KPIs.
- Add version-controlled, sanitized CloudWatch Agent configuration and exact Logs Insights query files if recovered from the original lab environment.

## Security

Do not commit AWS access keys, secret keys, session tokens, account-specific credentials, private IP details, or unredacted lab configuration. The AWS Academy lab environment may have expired; recreate resources only in an authorized account and review current AWS costs before deploying.

## Project information

- **Project:** AWS Clickstream Data Analytics — AnyCompany Café
- **Environment:** AWS Academy Data Engineering Lab
- **Report date:** 28 November 2026
- **Author:** Saleek Ali Vallikkad
