
# SentinelScan

SentinelScan is an AI-powered security log analysis tool built with Python and Qwen Coder. It analyzes security log entries, classifies potential threats, assigns severity scores, and generates security detection rules.

Originally developed as a Jupyter Notebook prototype, SentinelScan has evolved into a standalone command-line application.

## Features

- AI-powered security log classification
- BENIGN, SUSPICIOUS, MALICIOUS, and UNKNOWN classifications
- Severity scoring from 1 to 5
- Structured JSON output and defensive parsing
- Concurrent batch processing
- CSV and JSON result exports
- AI-generated Sigma detection rules
- Prompt injection safeguards
- Input validation and exception handling
- Secure API configuration using environment variables
- Offline automated unit testing with pytest
- Static security analysis with Semgrep

## Requirements

- Python 3
- OpenAI Python client
- pytest
- Semgrep
- Access to a compatible Qwen Coder API endpoint
- Valid API key

## Installation

Clone the repository:

```bash
git clone https://github.com/WaddleDee00/SentinelScan.git
cd SentinelScan
```

Install the required dependencies:

```bash
python -m pip install -r requirements.txt
```

## Configuration

Set the API endpoint and securely enter your API key using environment variables.

```bash
export QWEN_BASE_URL="https://gpustack.cds.utsa.edu/v1"
read -rsp "Enter your API key: " QWEN_API_KEY
export QWEN_API_KEY
```

These commands are intended for Bash. Access to the UTSA model server may require university network or VPN access.

## Usage

Display the available command-line options:

```bash
python logtriage.py --help
```

Analyze a security log dataset:

```bash
python logtriage.py --input ssh_auth_log.txt \
    --output triage_results.csv \
    --json triage_results.json \
    --limit 200 \
    --max-workers 4 \
    --rule sigma \
    --rule-out detection_rule.txt \
    --model qwen3-coder-next
```

Provide your own authorized security log file or sample dataset before running the application.

## Sample Analysis Results

SentinelScan analyzed 200 SSH authentication log entries during its final command-line execution.

| Classification | Count | Percentage |
|---|---:|---:|
| Benign | 119 | 59.5% |
| Suspicious | 72 | 36.0% |
| Malicious | 9 | 4.5% |
| Unknown | 0 | 0.0% |
| Total | 200 | 100% |

## Testing

Run the offline unit tests:

```bash
python -m pytest -v
```

All five provided unit tests passed successfully.

## Security Analysis

Run Semgrep static security analysis:

```bash
semgrep scan --config auto logtriage.py
```

Local scan results:

- Security rules executed: 290
- Files scanned: 1
- Security findings: 0

## Project Files

| File | Description |
|---|---|
| logtriage.py | Main command-line application |
| test_logtriage.py | Offline unit tests |
| requirements.txt | Python dependencies |
| triage_results.csv | CSV analysis results |
| triage_results.json | JSON analysis results |
| detection_rule.txt | Experimental AI-generated Sigma rule |
| README.md | Project documentation |
| LICENSE | MIT License |

## Security Considerations

API keys should never be stored directly in source code or uploaded to GitHub. Security logs and generated results should be reviewed for sensitive information before being shared.

AI-generated classifications and detection rules require human verification. Generated rules may contain incorrect detection logic and must be validated before production use.

Passing unit tests and static analysis does not guarantee that the application is free of vulnerabilities.

## License

This project is licensed under the MIT License.
