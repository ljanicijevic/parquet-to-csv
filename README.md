# Parquet to CSV Converter

Bulk convert parquet files to CSV format using Polars.

## Installation

```bash
pip install -r requirements.txt
```

## Usage

```bash
python convert.py --input /path/to/parquet/files --output /path/to/csv/output
```

### Options

| Option | Short | Default | Description |
|--------|-------|---------|-------------|
| `--input` | `-i` | `~/data` | Input directory containing parquet files |
| `--output` | `-o` | `~/output/csv` | Output directory for CSV files |
| `--workers` | `-w` | `4` | Number of parallel workers |

### Examples

```bash
# Use defaults
python convert.py

# Specify input and output
python convert.py -i ~/my-data -o ~/my-csvs

# Use 8 parallel workers for faster conversion
python convert.py -w 8
```

## Features

- Recursively finds all `.parquet` files in nested subdirectories
- Parallel processing for faster conversion
- Flattens output structure with folder prefixes to avoid name conflicts
  - `subfolder/data.parquet` becomes `subfolder_data.csv`
- Progress indicator showing conversion status
- Error handling for individual file failures
