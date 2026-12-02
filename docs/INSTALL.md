# LogLens installation and first run

This guide takes you from obtaining the project files to counting records in the sample CSV. It assumes basic familiarity with a terminal and CSV files. For the program's purpose and command-line options, see the [LogLens README](../README.md).

## Before you begin

You need Python **3.10 or newer** and the project files. A sample CSV is included, so you do not need your own logs for the first run.

LogLens uses only the Python standard library. 

## 1. Check your Python version

Open a terminal and run:

```bash
python --version
```

Confirm that the reported version is **3.10 or newer**. If `python` is unavailable, try `python3 --version` or `py --version`. Use the launcher that runs a supported version in all subsequent commands. The examples below use `python`.

If no launcher runs Python 3.10 or newer, install or update Python before continuing.

## 2. Obtain the project files

If you have already cloned or downloaded this repository, continue to step 3 using that copy.

1. Open this repository's main page on GitHub.
2. Select **Code**, then **Download ZIP**.
3. Extract the downloaded ZIP file.
4. Locate the extracted directory containing `loglens.py` and the `data` and `docs` folders. This directory is the **repository root**.

## 3. Open the repository root in your terminal

Use `cd` to change to the repository root. Replace `path/to/repository` below with the actual path to your cloned or extracted directory; keep the quotation marks if the path contains spaces.

```bash
cd "path/to/repository"
```

Keep your terminal in this directory for the remaining commands. The script is `loglens.py`, and the sample input is `data/sample_logs.csv`, both relative to this directory.

## 4. Run the sample

Count the sample file's `ERROR` records:

```bash
python loglens.py --file data/sample_logs.csv --level ERROR
```

Expected output:

```text
Records matching ERROR: 2
```

To count all records, omit the optional `--level` argument:

```bash
python loglens.py --file data/sample_logs.csv
```

Expected output:

```text
Records matching ALL: 6
```

These results confirm that the sample commands ran successfully. LogLens counts records; it does not diagnose failures or repair the CSV.

## 5. Use your own CSV

Before running a command, check that your file contains the exact headers `timestamp`, `level`, and `message`. Use uppercase log levels: `INFO`, `WARN`, or `ERROR`. See [the sample CSV](../data/sample_logs.csv) and the README's [input format](../README.md#input-format) for reference.

Replace `path/to/your-log.csv` below with the path to your file. A relative path starts from the repository root; you can also use an absolute path. Keep quotation marks around paths containing spaces. Your file does not need to be moved into the repository.

```bash
python loglens.py --file "path/to/your-log.csv" --level ERROR
```

The `--file` argument is required. Change `ERROR` to `INFO` or `WARN` to count a different level, or omit `--level ERROR` to count all records. The resulting count depends on your file's contents.

To view the available options, run:

```bash
python loglens.py --help
```

## Troubleshooting

| Problem | What to check |
| --- | --- |
| The terminal cannot find `python`. | Try `python3 --version` or `py --version`. Use a launcher that reports Python 3.10 or newer. If none is available, install or update Python. |
| Python cannot open `loglens.py`. | Confirm that the project files are extracted and your terminal is in the repository root, where `loglens.py` is located. |
| LogLens reports `File not found`. | Check the path supplied to `--file`. For the sample, use `data/sample_logs.csv` from the repository root. Quote paths containing spaces. |
| LogLens reports missing CSV columns. | Check that the first row contains the exact headers `timestamp`, `level`, and `message`. Compare it with the supplied sample CSV. |
| LogLens reports an invalid level or a missing argument. | Use uppercase `INFO`, `WARN`, or `ERROR` after `--level`, and include `--file` followed by a CSV path. Run `python loglens.py --help` to review the options. |
| LogLens reports `Cannot read file`. | Check that you have permission to read the selected CSV. Use a file you are authorized to access. |

## Getting help safely

If the problem continues, open an issue in this repository. Include your Python version, the command you ran, the error message, and the result you expected.

**Do not attach your entire original CSV or post private or sensitive log data publicly.** Remove sensitive information from commands and error messages. If needed, provide a sanitized, minimal CSV that reproduces the problem.

LogLens does not modify the input CSV or transmit it outside your computer. Posting a file in a public issue, however, shares its contents with others.
