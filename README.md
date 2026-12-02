# LogLens

LogLens is a local command-line Python script that counts records in a CSV log file. You can count all records or filter them by log level. It does not diagnose system failures, repair logs, or modify the input file.

This guide is for computing students and new technical interns who have used a terminal and understand basic CSV files but are new to LogLens.

## Requirements

- Python **3.10 or newer**.
- A CSV log file with the required headers described under [Input format](#input-format). A sample file is included for your first run.

LogLens uses only the Python standard library.

## Quick start

1. Follow the [installation guide](docs/INSTALL.md) to obtain the project files and check your Python version.
2. Open a terminal in the **repository root**, the directory containing `loglens.py` and the `data` and `docs` folders.
3. Run the command below to count the sample file's `ERROR` records.

The examples use `python`. If your computer uses `python3` or `py`, substitute that launcher in each command and ensure it runs Python 3.10 or newer.

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records, omit `--level`:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

## Input format

The CSV must contain these column headers, spelled exactly as shown:

| Header | Contents |
| --- | --- |
| `timestamp` | The time of the log entry. |
| `level` | The log level: `INFO`, `WARN`, or `ERROR` (uppercase). |
| `message` | The description of the logged event. |

See [the sample CSV](data/sample_logs.csv) for an example. To use your own CSV, replace `data/sample_logs.csv` in a command with its path. Relative paths are interpreted from your current terminal directory; keep the terminal in the repository root. Enclose paths containing spaces in quotation marks.

## Command-line options

| Option | Usage |
| --- | --- |
| `--file PATH` | Required. The path to the CSV file to read. |
| `--level LEVEL` | Optional. Count only records with the specified level: `INFO`, `WARN`, or `ERROR`. If omitted, count all records. |
| `--help` | Display the available command-line options. |

To view help, run:

```bash
python loglens.py --help
```

The output reports the number of matching records. It does not explain their causes or indicate whether a system is healthy.

## Data handling and support

LogLens reads files locally. It does not upload, transmit, or store input data outside your computer, and it does not modify the input CSV.

If a command fails, consult the installation guide's [troubleshooting section](docs/INSTALL.md#troubleshooting). If you still need help, open an issue in this repository with your Python version, the command you ran, the error message, and the result you expected.

**Do not post private or sensitive log data publicly.** Remove sensitive information from commands and error messages before sharing them. If an example is needed, provide a sanitized, minimal CSV that reproduces the problem instead of the original log file.
