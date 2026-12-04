# LogLens - Find Your Log Problems Fast

LogLens is a simple program that counts log records by their severity level. It is intended to make logging accessible to those who are new to it, such as undergraduate computing students and new technical interns. The program runs locally, and does not transmit, upload, or store the input data outside your computer. None of the input files are repaired, rewritten, or otherwise modifed by LogLens.

## Knowledge Prerequisites

* Basic understanding of CSV files
* Knowledge of basic terminal commands
  
## Installation

LogLens can be downloaded from this GitHub repository. For specific installation details, see [docs/INSTALL.md](https://github.com/kaa97-sfu/CMPT376W-A3/blob/main/docs/INSTALL.md)

## Input Format

Loglens takes a CSV file as input. it expects CSV column headers named exactly `timestamp`, `level`, and `message`.
The `level` column accepts 3 values: `INFO`, `WARN`, and `ERROR`. They are case sensitive.

An example of the correct structure can be seen below, as well as in this repository under [data/sample_logs.csv](https://github.com/kaa97-sfu/CMPT376W-A3/blob/main/data/sample_logs.csv)

| timestamp | level | message |
| --- | --- | --- |
| 2026-01-03T09:00:00Z | INFO | Startup complete |
| 2026-01-03T09:05:00Z | WARN | Memory usage high |
| 2026-01-03T09:10:00Z | ERROR | Connection lost |
|	2026-01-03T09:12:00Z | INFO | Retry started |
| 2026-01-03T09:15:00Z | ERROR | Connection lost again |
| 2026-01-03T09:20:00Z | WARN | Disk capacity low |

## Using the Program

The commands in these examples use `python`; on some computers, the Python launcher is `python3` or `py` instead. Adjust according to your system.

Ensure you are in the correct directory with `loglens.py`. To run the program, enter:\
```python loglens.py --file [logfile].csv --level [level]```

* The --file argument is required, and specifies the location of your CSV file. Replace the `[logfile]` with the correct path on your computer.
* The --level argument is optional. When omitted, it counts all records. If specifying a level, include one of `INFO`, `WARN`, or `ERROR`.

The program should output the number of records containing the specified severity level. 
For example, running\
```python loglens.py --file data/sample_logs.csv --level ERROR```\
with the sample CSV from above should output:\
```Records matching ERROR: 2```

If the severity level is omitted, such as:\
```python loglens.py --file data/sample_logs.csv```\
the expected output on the sample data is:\
```Records matching ALL: 6```

To see all valid command-line options, run `python loglens.py --help`.

## Problems and Troubleshooting
If you encounter any issues with setup or installation, please contact our team with a description of the problem. If necessary, we may direct you to open a private GitHub issue to share a sanitized sample of your files for diagnosis. Please do not post your private or sensitive log data publicly.
