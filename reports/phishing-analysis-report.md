
# Phishing Email Analysis Report

## 1. Objective
Analyze a suspicious email sample and identify phishing characteristics, including sender spoofing, email authentication failures, suspicious URLs, social engineering techniques, and attachments.

## 2. Sample Information
- Sample: phishing_sample.eml
- Impersonated organization: PayPal
- Subject: Urgent: Your Account Has Been Limited - Verify Now
- Sample type: Synthetic cybersecurity training email
- Analysis environment: Kali Linux

## 3. Sender Analysis
- Display name: PayPal Security
- From: security@yznphish.com
- Reply-To: recovery-support@paypal-account-help.ru
- Return-Path: bounce@mkt7.yznphish.com

Finding: The display name impersonates PayPal, while the sender, Reply-To, and Return-Path use unrelated domains.

## 4. Email Header Analysis

| Authentication check | Result |
|---|---|
| SPF | FAIL |
| DKIM | FAIL |
| DMARC | FAIL |

Additional observations:
- The sample contains multiple Received headers.
- The authentication results report SPF, DKIM, and DMARC failures.
- The spam filter marks the email as spam.
- Spam score: 9.8 (required score: 5.0).

Note: These are simulated results in a synthetic training sample.

## 5. Suspicious URL Analysis

Plain-text URL:
hxxps://yznphish[.]com/secure/login?ref=8834211

HTML URL:
https://yznphish.example.invalid/secure/login?ref=8834211

Findings:
- The URLs do not use an official PayPal domain.
- The message encourages the recipient to visit a login page.
- The plain-text and HTML URLs differ.

The URLs were not opened.

## 6. Social Engineering Indicators

The email uses urgency and fear-based language:
- "Your account access has been LIMITED"
- "within 24 hours"
- "permanently suspended"
- "permanent loss of funds"

These statements pressure the recipient to act quickly without verifying the sender.

## 7. Attachment Analysis

| Filename | MIME type | Classification |
|---|---|---|
| banner.png | image/png | Inline image |
| Invoice_Statement.pdf | application/pdf | Email attachment |

Finding: The PDF attachment is presented as an account statement. It was not opened or executed, so its safety has not been established.

## 8. Additional Indicators
- The sender impersonates a trusted payment service.
- The Reply-To domain differs from the sender domain.
- Email authentication checks fail.
- The message contains a suspicious login URL.
- The email uses account suspension threats.
- A PDF attachment is included to encourage interaction.

## 9. Conclusion

The analyzed sample exhibits multiple phishing characteristics, including brand impersonation, mismatched sender information, simulated authentication failures, suspicious URLs, urgency-based social engineering, and an unexpected PDF attachment.

The sample is synthetic and intended for educational practice. Its findings should not be treated as evidence from a real email delivery.

## 10. Tools Used
- Kali Linux
- GNU grep
- GNU sed
- Email source inspection

## 11. Safety Precautions
- Did not visit the suspicious URLs.
- Did not open or execute the attachment.
- Analyzed the email as text.
- Preserved the original sample for documentation.
