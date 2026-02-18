# Steam Review Insights: Support Intelligence Pipeline
Steam Review Insights is an end-to-end data processing pipeline designed to transform unstructured user feedback into actionable product intelligence. By leveraging automated log ingestion, PII redaction for data privacy, and pattern-based anomaly detection, this project simulates a real-time support ecosystem to identify technical root causes and streamline agent-assist workflows.

## Project Overview
The objective of this mini-project is to build a minimal pipeline that processes large-scale gaming reviews to assist support agents in diagnosing technical issues.

## Key Features:
Log Ingestion & Normalization: Converts Unix timestamps to ISO 8601 format and normalizes playtime metrics for standardized analysis.

Data Security (PII Redaction): Implements automated masking of author.steamid to protect user privacy and ensure responsible AI practices.

Anomaly Recognition: Utilizes regex-based pattern matching to isolate technical issues (crashes, performance lag, software bugs) from general feedback.

Agent-Assist Prototyping: Automatically maps detected issues to "Root-Cause Hypotheses" and "Known-Issue Playbooks".

Evaluation Metrics: Includes a simulated performance audit to calculate Precision, ensuring the reliability of the automated flags.

## Reference:
Marko M., 2021. Steam Reviews Dataset 2021. https://www.kaggle.com/datasets/najzeko/steam-reviews-2021/data
