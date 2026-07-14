# Data Pipeline Orchestrator

An agentic data pipeline orchestrator powered by **LlamaIndex** that translates natural language transformation requests into executable ETL steps. Uses function calling to interact with your data warehouse.

## Overview

Instead of writing SQL or dbt models manually, describe what you want in plain English:

> "Aggregate daily sales by region, join with the customer dimension table, and create a weekly rollup materialized view."

The agent decomposes this into:
1. Schema inspection of source tables
2. SQL generation for the aggregation
3. Join logic with the dimension table
4. Materialized view creation
5. Validation queries to verify output

## Key Features

- Natural language to SQL/dbt model generation
- Automatic schema discovery and validation
- Dry-run mode for previewing changes before execution
- Support for incremental and full-refresh strategies

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `WAREHOUSE_CONNECTION_STRING` | Yes | Connection string for the data warehouse |
| `LLM_ENDPOINT` | Yes | LLM serving endpoint |
| `MAX_PARALLEL_TASKS` | No | Max concurrent pipeline steps (default: 4) |
| `DRY_RUN` | No | Preview mode, no writes (default: false) |
