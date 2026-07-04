MLOps Task 0: Rolling Mean Signal Batch Job

A batch job that reads OHLCV data, computes a rolling mean on close, generates a binary signal, and writes metrics and logs. Deterministic, observable, and runs in Docker.

Files

run.py - main script
config.yaml - seed, window, version
data.csv - sample OHLCV input, 10000 rows
requirements.txt - dependencies
Dockerfile - container build
metrics.json - sample output from a successful run
run.log - sample log from a successful run

Running locally

pip install -r requirements.txt
python run.py --input data.csv --config config.yaml --output metrics.json --log-file run.log

All paths are passed in as arguments. Nothing is hard coded.

Docker

docker build -t mlops-task .
docker run --rm mlops-task

data.csv and config.yaml are baked into the image so the container runs on its own. It prints the final metrics JSON to stdout and exits 0 on success, non zero on failure.

How it works

1. Load and validate config.yaml. Requires seed, window, version.
2. Set numpy.random.seed(seed) so results are reproducible.
3. Load and validate data.csv. Checks the file exists, is not empty, parses cleanly, and has a close column.
4. Compute rolling_mean as close.rolling(window).mean().
5. Signal is 1 if close is greater than rolling_mean, else 0. The first window minus 1 rows do not have a full window yet, so their signal is set to 0 and they are left out of the signal_rate calculation.
6. Write metrics.json every run, success or failure, and run.log covering job start, config validation, rows loaded, processing steps, metrics summary, and job end.

Example metrics.json, success

{
  "version": "v1",
  "rows_processed": 10000,
  "metric": "signal_rate",
  "value": 0.4991,
  "latency_ms": 21,
  "seed": 42,
  "status": "success"
}

Example metrics.json, error

{
  "version": "v1",
  "status": "error",
  "error_message": "Input data file not found: nonexistent.csv"
}

Error handling

Covers missing input file, empty input file, invalid or unparseable CSV, missing close column, missing or invalid config fields, and a malformed config structure. In every case metrics.json still gets written with status error and a message, the exception is logged, and the process exits non zero.
