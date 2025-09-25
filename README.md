# GCP Pub/Sub to BigQuery Ingestion Pipeline

This project demonstrates a simple, serverless data pipeline for publishing messages to a Google Cloud Pub/Sub topic and ingesting them directly into a BigQuery table for real-time analytics. The pipeline consists of a Python script to simulate a data publisher and uses a BigQuery subscription for direct, no-code ingestion.

## Overview

This repository provides the necessary code and instructions to:
1.  **Publish** JSON messages to a Google Cloud Pub/Sub topic using a simple Python script.
2.  **Ingest** these messages from the Pub/Sub topic into a Google BigQuery table automatically.

This pattern is ideal for event logging, IoT data streaming, and other real-time data ingestion scenarios.