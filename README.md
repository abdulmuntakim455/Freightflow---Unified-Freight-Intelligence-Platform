# FreightFlow — Unified Freight Intelligence

### Supply Chain Data Engineering | Microsoft Fabric | PySpark

## Overview

FreightFlow is a data engineering project based on a freight logistics use case. The project focuses on processing freight shipment data using Microsoft Fabric and PySpark, following the Medallion Architecture.

The project explores data ingestion, data transformation, and data quality processes for building structured data suitable for downstream analytics.

## Business Problem

The logistics business scenario involves data originating from operational systems and multiple external files. Fragmented data sources and processing challenges make it difficult to maintain consistent and reliable freight analytics.

The objective is to establish a structured data processing workflow using a Lakehouse architecture.

## Architecture

The project follows the Medallion Architecture:

- **Bronze Layer:** Raw data ingestion and storage.
- **Silver Layer:** Data transformation, standardization, and data quality validation.
- **Gold Layer:** Structured data prepared for analytical consumption.

## Technology Stack

- Microsoft Fabric
- Apache Spark
- PySpark
- Python
- Delta Lake
- Medallion Architecture

## Current Repository Contents

| File | Description |
|---|---|
| `Notebook_BRONZE_TO_SILVER_FREIGHT_NEW.html` | HTML export of the notebook |
| `Reference_Documents/` | Business problem and architecture reference documents |

## Project Status

The repository currently contains the Bronze-to-Silver freight transformation notebook and the associated reference materials.

Additional project components will be documented here as they are implemented.

## Disclaimer

This project is developed for educational and portfolio purposes using a logistics case study. Opex Logistics Group is the business scenario referenced in the project documentation.
