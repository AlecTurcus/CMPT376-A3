# Set up LogLens

## Check Python

Open a terminal and check your Python version.

```bash
python --version
```

LogLens requires Python 3.10 or newer and uses the Python standard library. If `python` is unavailable or reports an older version, try `python3 --version` or `py --version`. Use the launcher that reports a supported version in place of `python` in both documents. Install or upgrade Python if needed.

## Get the project files

1. On this repository's main page on GitHub, select **Code**, then **Download ZIP**.
2. Extract the ZIP.
3. Open a terminal in the extracted folder containing `loglens.py` and `data/`. This folder is the repository root.

## Verify the setup with the sample log

From the repository root, run this command to count all records in [`data/sample_logs.csv`](../data/sample_logs.csv).

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output

```text
Records matching ALL: 6
```

## Run LogLens on your own file

Your CSV must contain the exact headers `timestamp`, `level`, and `message`. See the [CSV header table](../README.md#use-your-own-csv) for what goes in each column.

From the repository root, replace `path/to/my log.csv` with the path to your CSV. Use a full path or one relative to the repository root. Keep double quotes around a path that contains spaces.

```bash
python loglens.py --file "path/to/my log.csv" --level WARN
```

Use `INFO`, `WARN`, or `ERROR` with `--level`. Omit `--level` to count all records.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| LogLens reports `File not found` | Check the path after `--file`. If it’s a relative path, check it from the repository root. |
| LogLens reports `CSV must contain timestamp, level, and message columns` | Check that the first row of the CSV contains those exact header names. |

If you report a problem in a public issue, describe what happened and share the command and error message with private details removed. Use the bundled sample or a small fictional CSV if you need to show the input.
