# LogLens

LogLens helps undergraduate computing students and new technical interns count records in CSV logs. Count all records or filter by one log level. LogLens reads the CSV locally in read-only mode.

## Try the sample log

Use Python 3.10 or newer. See the [setup guide](docs/INSTALL.md) for help checking Python and getting the project files.

Open a terminal in the repository root, the folder containing `loglens.py`. Run this command to count `ERROR` records in the bundled sample, [`data/sample_logs.csv`](data/sample_logs.csv).

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output

```text
Records matching ERROR: 2
```

## Use your own CSV

Your CSV must contain these exact headers.

| Header | Contents |
| --- | --- |
| `timestamp` | Time of the log entry |
| `level` | Log level, such as `INFO`, `WARN`, or `ERROR` |
| `message` | Text of the log entry |

Use `--file` to supply the CSV path. Use `--level` with `INFO`, `WARN`, or `ERROR` to filter, or omit it to count all records. See the [example for your own CSV](docs/INSTALL.md#run-loglens-on-your-own-file) and [troubleshooting](docs/INSTALL.md#troubleshooting).
