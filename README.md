# 08 - SSL/TLS Certificate Checker

## Overview

Checks certificate issuer, validity dates, and TLS endpoint metadata for operational security monitoring.

## Tech Stack

- Python 3
- Linux command-line tools

## Folder Structure

- `src/main.py`: Starter entrypoint
- `data/`: Input files
- `output/`: Generated reports
- `tests/`: Future test cases

## Run Steps

1. Go to this project folder.

```bash
cd projects/08-ssl-tls-certificate-checker
```

2. (Optional) create and activate a virtual environment.

```bash
python3 -m venv .venv
source .venv/bin/activate
```

3. Run the project.

```bash
python3 src/main.py --host example.com --port 443
```

4. Check generated files inside `output/`.

## Example Command

```bash
python3 src/main.py --host example.com --port 443
```

## Safety Note

Use this project only on systems, networks, and domains you own or are authorized to test.
