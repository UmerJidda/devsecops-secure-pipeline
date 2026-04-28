# DevSecOps Secure CI/CD Pipeline

A production-style DevSecOps pipeline integrating security across the CI/CD lifecycle using automated security scanning and containerization.

---

## What this project does

This pipeline ensures that every code change is automatically:

- Scanned for vulnerabilities (SAST)
- Checked for insecure dependencies
- Analyzed for container vulnerabilities
- Validated for Infrastructure-as-Code misconfigurations

---

## Architecture

1. Developer pushes code
2. GitHub Actions pipeline triggers
3. Security checks run:
   - Semgrep (SAST)
   - pip-audit (dependency scan)
   - Trivy (container scan)
   - Checkov (Terraform scan)
4. Docker image is built securely
5. Pipeline fails if vulnerabilities are detected

---

## Tech Stack

- Python (Flask)
- Docker
- GitHub Actions
- Terraform

### Security Tools
- Semgrep
- pip-audit
- Trivy
- Checkov

---

## Pipeline Stages

- Code Checkout  
- Static Code Analysis (SAST)  
- Dependency Scanning  
- Docker Build  
- Container Security Scan  
- IaC Security Scan  

---

## Why this matters

This project demonstrates:
- Shift-left security
- Automated vulnerability detection
- Secure CI/CD design
- Real-world DevSecOps practices

---

## Future Improvements

- Add secrets scanning (Gitleaks)
- Integrate SBOM generation
- Add deployment stage (Kubernetes)
- Integrate with SIEM

---

## Author

Umer Jidda  
Cloud Security | DevSecOps | Offensive Security