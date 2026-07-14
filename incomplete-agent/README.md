# Utility Scripts

A collection of helper scripts for data processing and file conversion.

## Scripts

- `convert.py` — converts CSV files to Parquet format
- `validate.py` — validates JSON schemas against sample data
- `upload.py` — bulk uploads files to S3

## Usage

```bash
python convert.py --input data.csv --output data.parquet
python validate.py --schema schema.json --data sample.json
python upload.py --bucket my-bucket --prefix uploads/
```

## Requirements

- Python 3.10+
- pandas
- boto3
