# LogLens

LogLens is a local, command-line Python tool that counts records in CSV log files by severity (`INFO`, `WARN`, and `ERROR`).

Designed for undergraduate computing students and new technical interns, LogLens helps you quickly summarize structured log data. It operates in read-only mode and never modifies your input CSV files. All processing happens locally on your machine without uploading or transmitting data.

See [docs/INSTALL.md](docs/INSTALL.md) for setup and usage instructions.

## Requirements

- **Python 3.10 or newer:** LogLens only uses the Python standard library, so no `pip` installation or third-party packages are necessary.
- **Command-line terminal:** Commands in this documentation use `python`, although some systems may use `python3` or `py` instead.

## Get started

First, get the project files from GitHub. Then install the program using `pip install log-lens` and run it by typing `loglens`. If you can't make it work, see docs/INSTALL.md. You probably won't need those instructions.

## Using the program

Run the following command after you have found the correct folder:

`loglens --input mylog.csv --severity error`

The software scans your log, fixes mistakes, and shows you what went wrong. You will see a number once it is finished. You can also run it on real production files without worrying about any side effects.

## Input format

The input should be a CSV file. Log files tend to have fields describing the time and what happened, but LogLens is flexible and will work with whatever columns your monitoring system uses. A small example is included somewhere in this repository.

## Questions

If something doesn't work, just contact the developers or create an issue. Make sure you describe the problem so somebody can help. This is a basic tool, so the instructions should be pretty obvious.
