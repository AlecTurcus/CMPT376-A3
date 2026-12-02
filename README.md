# LogLens

LogLens is a local, command-line Python tool that counts records in CSV log files by severity (`INFO`, `WARN`, and `ERROR`).

Designed for undergraduate computing students and new technical interns, LogLens helps you quickly summarize structured log data. It operates in read-only mode and never modifies your input CSV files. All processing happens locally on your machine without uploading or transmitting data.

## Requirements

- **Python 3.10 or newer:** LogLens only uses the Python standard library, so no `pip` installation or third-party packages are necessary.
- **Command-line terminal:** Commands in this documentation use `python`, although some systems may use `python3` or `py` instead.

## Get started

1. **Download the files:** Open your terminal and clone this repository using `git clone https://github.com/AlecTurcus/CMPT376-A3.git`.
2. **Open the repository root:** In your terminal, navigate (`cd`) to the root project folder containing `loglens.py`.
3. **Run a test:** Run LogLens on the included sample file (`data/sample_logs.csv`):

    ```bash
    python loglens.py --file data/sample_logs.csv
    ```

    Expected output:
    
    ```
    Records matching ALL: 6
    ```

See [docs/INSTALL.md](docs/INSTALL.md) for detailed setup and usage instructions.

## Using the program

Run `loglens.py` from the repository root using `--file <path>` to specify a CSV log file and an optional `--level <severity>` flag (default is `ALL`) to filter by severity:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

LogLens prints a single summary line in the format `Records matching <LEVEL>: <count>`.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
