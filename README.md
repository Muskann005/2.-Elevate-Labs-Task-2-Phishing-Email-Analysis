
# Elevate Labs Cyber Security Internship – Task 2

## Analyze a Phishing Email Sample

### Objective
Identify phishing characteristics in a suspicious email sample by examining sender details, email headers, URLs, attachments, and social engineering techniques.

### Tools Used
- Kali Linux
- GNU grep
- GNU sed
- Email source inspection

### Project Structure
```text
Elevate-Labs-Task-2-Phishing-Email-Analysis/
├── README.md
├── sample/
│   └── phishing_sample.eml
├── reports/
│   └── phishing-analysis-report.md
└── screenshots/
```

### Analysis Performed
1. Examined sender and Reply-To addresses.
2. Inspected email headers and authentication results.
3. Identified suspicious URLs.
4. Examined urgency and threatening language.
5. Identified email attachments.
6. Documented phishing indicators.

### Key Findings
- PayPal brand impersonation.
- Mismatched sender and Reply-To domains.
- SPF, DKIM, and DMARC failures in the sample.
- Suspicious login URLs.
- Urgency-based social engineering.
- Unexpected PDF attachment.

### Deliverables
The detailed findings are available in `reports/phishing-analysis-report.md`.

### Safety Note
This is a synthetic cybersecurity training sample. Suspicious URLs were not visited, and the attachment was not opened or executed.
