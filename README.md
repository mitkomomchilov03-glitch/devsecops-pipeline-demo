# devsecops-pipeline-demo
Learning

# DevSecOps Pipeline Demo

This project checks my code for security problems.
It runs automatically every time I push code to GitHub.

## What it checks

**1. Secrets (Gitleaks)**
It looks for passwords and keys in my code.
It checks all old commits too.
If it finds one, the pipeline fails.

**2. Old and unsafe packages (Trivy)**
It reads my `requirements.txt` file.
It checks if my packages have known security problems.
If a problem is HIGH or CRITICAL, the pipeline fails.

## My tests

**Test 1: Secret**
- I added a fake AWS key.
- The pipeline failed.
- I removed the key.
- The pipeline passed.

**Test 2: Unsafe package**
- I used an old version: `requests==2.19.1`.
- The pipeline failed.
- I updated to `requests==2.32.3`.
- The pipeline passed.

## What I learned
- Security checks can run by themselves.
- A failed pipeline is good. It stops mistakes early.
- A deleted key is still in the Git history. A real key must be replaced.
