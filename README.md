# AI Supply Chain Risk Monitoring Platform

## Overview

This project implements a comprehensive AI platform for supply chain risk monitoring and prediction, designed for manufacturing, retail, and automotive companies.

## Architecture

- **Data Layer**: Real-time news APIs, satellite imagery, shipping data
- **AI Layer**: Risk prediction models + LLM for situation reports
- **Database**: TimescaleDB for time-series risk data
- **Frontend**: React + supply chain visualization
- **Integration**: ERP systems (SAP, Oracle)

## Features

1. Multi-tier supplier mapping (tier 1, 2, 3 suppliers)
2. Real-time risk monitoring (news, weather, geopolitics, financials)
3. Disruption prediction (ML models on historical data)
4. Alternative supplier recommendations
5. Impact analysis (which products affected)
6. Executive alerts (SMS/email for critical risks)

## Installation

1. Install dependencies
2. Set up database connections
3. Configure environment variables

## Usage

Run the platform with:

```bash
npm start
```

## License

MIT