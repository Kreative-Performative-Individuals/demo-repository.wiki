### **Documentation for Security Scan Pipeline**

The `devsecops.yml` file implements a GitHub Actions workflow for **security scanning** as part of a DevSecOps pipeline. This workflow is designed to integrate **Secret Scanning**, **Software Component Analysis (SCA)**, and **Infrastructure as Code (IaC) scanning** into the CI/CD process.

## **DevSecOps Pipeline**
The following image summarizes what a DevSecOps pipeline looks like
![DevSecOps pipeline, accessible at: https://owasp.org/www-project-devsecops-guideline/](https://owasp.org/www-project-devsecops-guideline/assets/images/DevSecOps-pipeline.png)

### **DevSecOps Pipeline Stages (Brief Descriptions)**

- **Secret Scanning**: Detects exposed credentials, API keys, and secrets in the codebase to prevent accidental leaks.  
- **Software Composition Analysis (SCA)**: Scans project dependencies for known vulnerabilities in libraries and packages.  
- **Static Application Security Testing (SAST)**: Analyzes source code for security vulnerabilities without running the application.  
- **Infrastructure as Code (IaC) Scanning**: Examines configuration files (e.g., Terraform, Kubernetes) for misconfigurations and security risks.  
- **Container Scanning**: Scans container images for vulnerabilities in their base OS and included software libraries.  
- **Dynamic Application Security Testing (DAST)**: Simulates attacks on a running application to identify runtime vulnerabilities like SQL injection or XSS.  
- **Infrastructure Scanning**: Assesses live infrastructure (e.g., servers, networks) for vulnerabilities and misconfigurations.  
- **Compliance Check / Policy as Code (PaC)**: Verifies adherence to security and regulatory policies using automated rules and frameworks.  
---

## **Overview**

**Workflow Name**: `Security Scan Pipeline`
** Source**: The `Security Scan Pipeline` has been created assembling recipes provided in the [Trivy Actions repo](https://github.com/aquasecurity/trivy-action).

### **Triggers**
The pipeline runs on the following events:
1. **Push**: Triggered when code is pushed to the `main` branch.
2. **Pull Request**: Triggered when a pull request is created or updated.
3. **Schedule** (Optional): Includes a placeholder for a **weekly scan** every Monday at midnight UTC using cron syntax:
   ```yaml
   schedule:
     - cron: '0 0 * * 1'
   ```

### **Permissions**
- The workflow operates with **read-only permissions** to repository contents.
- Specific steps like SARIF uploads use additional permissions:
  - **`security-events: write`** (for GitHub Security Tab uploads).
  - **`actions: read`** (for private repositories).

---

## **Jobs**

### **1. Secret Scanning & Software Component Analysis (SCA)**
This job uses Trivy to scan the file system for secrets and vulnerabilities in dependencies.

#### **Steps**
1. **Checkout Code**:
   - Downloads the repository's contents for scanning.
   ```yaml
   - name: Checkout code
     uses: actions/checkout@v4
   ```

2. **Generate Trivy Vulnerability Report**:
   - Runs Trivy in `fs` mode to scan the file system.
   - Generates a JSON report (`trivy-report.json`) with detailed findings.
   - **Does not fail the workflow** regardless of findings (`exit-code: 0`).
   ```yaml
   - name: Generate Trivy Vulnerability Report
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: "fs"
       output: 'trivy-report.json'
       format: 'json'
       scan-ref: '.'
       exit-code: '0'
   ```

3. **Upload Report**:
   - Saves the report as a GitHub Actions artifact for review.
   ```yaml
   - name: Upload Vulnerability Scan Results
     uses: actions/upload-artifact@v4
     with:
       name: trivy-report
       path: trivy-report.json
       retention-days: 30
   ```

4. **Fail Build on High/Critical Vulnerabilities**:
   - Re-runs Trivy in `fs` mode.
   - Fails the job if high or critical vulnerabilities are found (`exit-code: 1`).
   - Outputs a summary in **table format** for quick inspection in logs.
   ```yaml
   - name: Fail build on High/Critical Vulnerabilities
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: "fs"
       format: 'table'
       scan-ref: '.'
       severity: HIGH,CRITICAL
       ignore-unfixed: true
       exit-code: '1'
       skip-setup-trivy: true
   ```


### **2. Infrastructure as Code (IaC) Analysis**
This job uses Trivy to analyze IaC files for misconfigurations and vulnerabilities.

#### **Steps**
1. **Checkout Code**:
   - Downloads the repository's contents.
   ```yaml
   - name: Checkout code
     uses: actions/checkout@v4
   ```

2. **Run Trivy in IaC Mode**:
   - Scans IaC files using Trivy's `config` mode.
   - Generates results in **SARIF format** for integration with GitHub's Security tab.
   - Fails the job on critical or high vulnerabilities.
   ```yaml
   - name: Run Trivy vulnerability scanner in IaC mode
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: 'config'
       hide-progress: true
       format: 'sarif'
       output: 'trivy-results.sarif'
       exit-code: '1'
       ignore-unfixed: true
       severity: 'CRITICAL,HIGH'
   ```

3. **Upload SARIF Results**:
   - Publishes the SARIF file to GitHub’s Security tab for visibility.
   ```yaml
   - name: Upload Trivy IaC scan results
     uses: github/codeql-action/upload-sarif@v3
     with:
       sarif_file: 'trivy-results.sarif'
   ```
---
## **Terminology**
This section provides definition and terminology for the less-known concepts in this pipeline that would require more search

### **SARIF**
**SARIF** (Static Analysis Results Interchange Format) is a standardized file format for representing the results of static analysis tools. 
- Purpose in IaC Scanning: Trivy outputs scan results in SARIF format so they can be uploaded to GitHub’s Security tab for centralized visibility and tracking of vulnerabilities.
- Example: The `trivy-results.sarif` file is uploaded during the `iac-scan` job to GitHub, enabling users to view detailed misconfiguration findings directly in the repository interface.

### **Artifact**
An **artifact** in this context is a file or set of files generated during a workflow and uploaded to GitHub Actions for later review or download. For example:
- In this pipeline, the Trivy JSON report is uploaded as an artifact, in the `fs-scan` job (Secret Scanning & SCA).
- Artifacts are retained for a specified number of days (default: 90, but set to 30 in this case) and can be accessed through the GitHub Actions interface.

Artifacts allow you to preserve and access scan results after the workflow completes.

---

## **Future Enhancements**
The file includes placeholders for additional stages:
1. **Static Application Security Testing (SAST)**: Potentially using **Bandit** for Python code analysis.
2. **Dynamic Application Security Testing (DAST)**: Potentially using **OWASP ZAP** for testing live applications.
3. **Container Scanning**: Using Trivy to scan Docker images for vulnerabilities.

---

## **Conclusion**
This workflow effectively integrates key security scans into the CI/CD process, ensuring high code quality and secure configurations. By addressing the suggestions above, the pipeline will be even more robust and maintainable.