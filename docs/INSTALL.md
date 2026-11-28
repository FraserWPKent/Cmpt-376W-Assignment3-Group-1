# Installation and Tutorial

The tutorial runs the script using `python`. Other operating systems may use `python3` or `py`. Please check the Python launcher installed on your system before proceeding. 

## Requirements

* Python `3.10` or newer

Pip or other third-party dependencies are not required.

## Installation

Download the repository as a ZIP file and extract. 

To verify the installation, open the command-line in the repository root, the same location as `LogLens.py`, and run:
```bash
python loglens.py --help
```

## Problems and fixes

* `CSV must contain timestamp, level, and message columns`: Ensure that column headers are named exactly `timestamp`, `level`, and `message`.
* `File not found`: Ensure that the file path name is correct or that the file exists before trying again.
* `Cannot read file`: Ensure the file has sufficient access permissions before trying again. 

For further support, open a [public issue on GitHub](https://github.com/FraserWPKent/Cmpt-376W-Assignment3-Group-1/issues) with a description of the problem and steps to reproduce it. Do **not** attach private or sensitive log data with your report. If CSV log data is needed, post a sanitized, minimal example.
