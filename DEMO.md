# SentinelScan Demonstration

SentinelScan is an AI-powered command-line security log analysis tool that classifies security events, assigns severity scores, exports structured results, and generates detection rules using Qwen Coder.

## 1. Command-Line Interface

The help command displays the available arguments and configuration options.

![CLI Help Output](screenshots/cli_help.png)

## 2. End-to-End Execution

SentinelScan successfully analyzed 200 SSH authentication log entries and generated CSV results, JSON results, and a detection rule.

| Classification | Count |
|---|---:|
| Benign | 119 |
| Suspicious | 72 |
| Malicious | 9 |
| Unknown | 0 |
| Total | 200 |

![End-to-End Execution](screenshots/execution.png)

## 3. Generated Sigma Detection Rule

The application generated an experimental Sigma detection rule based on suspicious and malicious log entries. The rule requires further validation before production use.

![Generated Detection Rule](screenshots/detection_rule.png)

## 4. Automated Unit Testing

All five offline unit tests passed successfully, demonstrating JSON parsing, input validation, exception handling, batch processing, and rule generation when no suspicious findings exist.

![Pytest Results](screenshots/tests.png)

## Future Improvements

I would improve SentinelScan by adding automated validation of generated Sigma rules to reduce detection errors. I would also expand its support for additional security log formats and improve its resistance to prompt injection attacks.
