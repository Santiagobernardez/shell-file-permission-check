# Shell File Permission Check

A simple and secure Bash script that validates a file's existence and checks for insecure permissions.

## What this script does

- Verifies that a file path is provided as an argument
- Checks if the file exists
- Retrieves file permissions using stat
- Detects insecure permissions (greater than 644)
- Provides actionable security recommendations

## Why this matters

Incorrect file permissions are a common security risk in Linux systems.  
This script helps identify misconfigured permissions that could expose sensitive data.

## Usage

bash
./quick_file_check.sh filename.txt
