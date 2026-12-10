# Privacy Risk Score Dashboard

A Python practice project that scores privacy risk across sample department datasets. It flags high-risk personal data fields and records kept past a retention limit, gives each department a Low, Moderate or High score, and writes the results to an HTML dashboard.

## Objectives

- Show privacy risk exposure across datasets at a glance.
- Quantify risk scores based on GDPR-aligned indicators (e.g., sensitive personal data, expired retention periods).
- Provide a simple, scalable reporting mechanism that supports Privacy by Design initiatives.

## Core Features

- Scans structured data sources (CSV files) for high-risk personal identifiers.
- Flags violations of defined data retention policies (default threshold: 5 years).
- Calculates and classifies departmental risk (Low, Moderate, High).
- Generates dynamic HTML dashboards summarizing risk posture across business units.
- Modular design enabling future integration into broader risk and compliance systems.

## Usage

### Install the required dependencies:

```bash
pip install pandas
```

### Execute the scanning and reporting pipeline:

```bash
python scripts/run_dashboard.py
```

### Review the generated dashboard located at:

```bash
reports/privacy_risk_dashboard.html
```

## Potential Extensions

- Integration with real-time data streams and SIEM systems.
- Advanced weighting of risk factors based on business impact assessments.
- Support for regulatory mappings beyond GDPR (e.g., CCPA, CPRA, LGPD).
- Expansion to include automated remediation recommendations.

## License

MIT License © Mehreen Kabir

