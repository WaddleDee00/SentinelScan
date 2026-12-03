# SentinelScan

SentinelScan is an AI-powered security log analysis tool built with Python and Qwen Coder. It analyzes security log entries, classifies potential threats, assigns severity scores, and generates security assessment reports.

## Features

- AI-powered security log classification
- BENIGN, SUSPICIOUS, MALICIOUS, and UNKNOWN classifications
- Severity scoring from 1 to 5
- Structured JSON output and defensive parsing
- Concurrent batch processing
- CSV and JSON result exports
- AI-generated Sigma detection rules
- Prompt injection defense
- Input validation and offline automated testing
- Secure API key handling using getpass

## Sample Analysis Results

SentinelScan analyzed 200 SSH authentication log entries:

| Classification | Count |
|---|---:|
| Benign | 120 |
| Suspicious | 71 |
| Malicious | 9 |
| Unknown | 0 |

## Requirements

- Python 3
- Jupyter Notebook or JupyterLab
- OpenAI Python client
- Access to a compatible Qwen Coder API endpoint
- Valid API key

## How to Run

1. Download or clone this repository.
2. Open the latest Jupyter Notebook.
3. Install the required OpenAI client using the notebook's installation cell.
4. Configure the API endpoint and enter your API key through the hidden prompt.
5. Upload a security log dataset and configure the filename.
6. Run the notebook cells in order.
7. Review the generated classifications, analysis results, and detection rule.

## Security Considerations

API keys should never be stored directly in the source code or uploaded to GitHub. Security logs should be reviewed for sensitive information before being shared.

AI-generated classifications and detection rules require human verification before being used in production environments.

## License

MIT License.
