# HTTP-Security-Header-Analysis-
HTTP Security Header Analyzer

Overview

This Python script analyzes the HTTP response headers of a website and checks whether important security headers are present.

Features

- Sends an HTTP request to a target URL.
- Detects common HTTP security headers.
- Reports whether each header is found or missing.
- Handles connection errors gracefully.

Security Headers Checked

- Strict-Transport-Security (HSTS)
- Content-Security-Policy (CSP)
- X-Frame-Options
- X-Content-Type-Options

Technologies Used

- Python 3
- Requests Library

Requirements

Install the required package:

pip install requests

How to Run

python security_header_checker.py

Example

verify_headers("http://localhost:8000")

Sample Output

==================================================
HTTP SECURITY HEADER ANALYSIS
==================================================

Target: http://localhost:8000

[FOUND] X-Frame-Options
[MISSING] Content-Security-Policy

Learning Outcomes

- Understanding HTTP response headers.
- Learning the importance of web security headers.
- Using the Requests library for HTTP communication.
- Basic web security assessment using Python.