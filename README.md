# Sneha Bankapalli

Senior Data Engineer · Austin, Texas

I started in banking, reconciling daily transactions. Later I worked on network events and healthcare records. Today I modernize credit card pipelines at SoFi. The question I keep coming back to is simple. If two reports have the same total, how do I know they agree on every transaction?

[Portfolio](https://snehabankapalli.github.io/) · [Résumé](https://snehabankapalli.github.io/resume/) · [Research lab](https://snehabankapalli.github.io/#case-studies) · [LinkedIn](https://www.linkedin.com/in/sneha-bnkp/)

## What I work on

At SoFi, I cut a financial batch run from 24 hours to 4 by changing how EMR Serverless and Snowflake handle incremental data. At Optum, I built pipelines for more than 50 million patient records and worked on validation and lineage for healthcare reporting.

## Public projects

These are independent examples. The scale and runtime figures above describe my professional work.

| Where to start | What to look for |
| --- | --- |
| [Real-time fintech pipeline](https://github.com/Snehabankapalli/real-time-fintech-pipeline-kafka-spark-snowflake) | Follow a card transaction through Spark validation, rejected records and Snowflake writes. |
| [Data Platform Control Tower](https://github.com/Snehabankapalli/data-platform-control-tower) | Run a local dashboard with synthetic incidents and trace which downstream reports depend on a pipeline. |
| [Warehouse migration](https://github.com/Snehabankapalli/modern-data-platform-migration) | Explore incremental extraction, source contracts and dbt order models. |
| [Observability dashboard](https://github.com/Snehabankapalli/data-engineering-observability-platform) | See how I connect dbt run history and Snowflake diagnostics to a FastAPI backend. |
| [Healthcare data lake](https://github.com/Snehabankapalli/hipaa-data-lake-aws) | Review a field masking example and the limitations of rule-based redaction. |
| [Pipeline diagnosis](https://github.com/Snehabankapalli/ai-sql-agent-for-data-analytics-automation) | Inspect the decision to send a Snowflake anomaly to Slack for review. |

## A small experiment you can run

I swapped two payments between synthetic claims. The count and total still matched. A comparison by claim ID caught both errors. I then tried interrupting a batch and replaying it.

[Run the recovery experiment](https://github.com/Snehabankapalli/snehabankapalli.github.io/tree/main/studies/healthcare) with Node.js and no cloud account. The notes include the inputs, measured in-memory timings and the failure cases I still need to test.

## Background

M.S. Information Technology, Valparaiso University · Microsoft Azure Data Engineer (DP-203) · Azure Fundamentals (AZ-900) · Six Sigma · ITIL
