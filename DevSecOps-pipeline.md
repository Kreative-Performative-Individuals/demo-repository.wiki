### **Documentation for Security Scan Pipeline**

The `devsecops.yml` file implements a GitHub Actions workflow for **security scanning** as part of a DevSecOps pipeline. This workflow is designed to integrate **Secret Scanning**, **Software Component Analysis (SCA)**, **Static Application Security Testing (SAST)**, and **Infrastructure as Code (IaC) scanning** into the CI/CD process.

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

**Source**: The `Security Scan Pipeline` has been created assembling recipes provided in the [Trivy Actions repo](https://github.com/aquasecurity/trivy-action), and by using [Bandit](https://bandit.readthedocs.io/en/latest/index.html) directly.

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
The workflow uses the following permissions:
- **`contents: read`**: Fetch repository contents.
- **`security-events: write`**: Upload SARIF results to the GitHub Security tab.
- **`actions: read`**: Required for private repositories to fetch Action run status.

---

## **Jobs**

### **1. Secret Scanning & Software Component Analysis (SCA)**
This job uses Trivy to scan the file system for secrets and vulnerabilities in dependencies.

#### **Steps**
1. **Checkout Code**:
   - Pulls the repository contents for analysis.
   ```yaml
   - name: Checkout code
     uses: actions/checkout@v4
   ```

2. **Generate JSON Report with Dynamic File Name**:
   - Creates a JSON vulnerability report with a timestamped file name.
   ```yaml
   - name: Set JSON report file name
     run: echo "REPORT_NAME=trivy-fs-report-$(date +'%Y-%m-%d_%H-%M').json" >> $GITHUB_ENV
   ```

3. **Run Trivy to Generate JSON Report**:
   - Scans the repository for secrets and vulnerabilities, generating a JSON report.
   ```yaml
   - name: Run Trivy in fs mode, generate JSON vulnerability report
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: "fs"
       output: '${{ env.REPORT_NAME }}'
       format: 'json'
       exit-code: '0'
   ```

4. **Upload JSON Report**:
   - Saves the JSON report as an artifact for review.
   ```yaml
   - name: Upload vulnerability scan results (JSON)
     uses: actions/upload-artifact@v4
     with:
       name: trivy-fs_json-report
       path: ${{ env.REPORT_NAME }}
       retention-days: 30
   ```

5. **Run Trivy to Generate SARIF Report**:
   - Scans the repository and generates a SARIF report for upload to GitHub Security tab.
   ```yaml
   - name: Run Trivy in fs mode, generate SARIF vulnerability report
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: "fs"
       output: 'trivy-fs_sarif-report.sarif'
       format: 'sarif'
       exit-code: '0'
   ```

6. **Upload SARIF Report**:
   - Publishes the SARIF report to GitHub Security tab.
   ```yaml
   - name: Upload vulnerability scan results (sarif)
     uses: github/codeql-action/upload-sarif@v3
     if: always()
     with:
       sarif_file: 'trivy-fs_sarif-report.sarif'
   ```

7. **Fail Build on High/Critical Vulnerabilities**:
   - Fails the build if high or critical vulnerabilities are found.
   - Currently disabled, to let every commit pass through.
   ```yaml
   - name: Run Trivy in fs mode, fail build on high/critical vulnerabilities
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: "fs"
       format: 'table'
       severity: HIGH,CRITICAL
       ignore-unfixed: true
       exit-code: '1'
   ```
### **2. Static Application Security Testing (SAST) with Bandit**
This stage performs SAST using Bandit to analyze Python code for vulnerabilities and generates JSON and SARIF reports for review.

#### **Steps**
1. **Checkout Code**:
   - Fetches repository contents for analysis.
   ```yaml
   - name: Checkout code
     uses: actions/checkout@v4
   ```

2. **Set Up Python**:
   - Installs Python runtime for running Bandit.
   ```yaml
   - name: Set up Python
     uses: actions/setup-python@v5
     with:
       python-version: '3.x'
   ```

3. **Install Bandit**:
   - Installs Bandit with SARIF and TOML support.
   ```yaml
   - name: Install dependencies
     run: |
       python -m pip install --upgrade pip
       pip install bandit[sarif,toml]
   ```

4. **Set Dynamic JSON Report File Name**:
   - Generates a dynamic file name for the JSON report based on the current date and time.
   ```yaml
   - name: Set Bandit JSON report file name
     run: echo "BANDIT_REPORT_NAME=bandit-report_$(date +'%Y-%m-%d_%H-%M').json" >> $GITHUB_ENV
   ```

5. **Run Bandit and Generate Reports**:
   - Runs Bandit to generate both JSON and SARIF reports.
   - **Command Details**:
     - `set +e`: Ensures both reports are generated even if vulnerabilities are found.
     - `-r .`: Recursively scans the codebase.
     - **`continue-on-error: true`**: Ensures subsequent steps run even if the current step fails, allowing the pipeline to generate all reports (e.g., JSON and SARIF) or upload artifacts regardless of vulnerabilities found.
     ```yaml
     - name: Run Bandit, generate reports
       run: |
         set +e
         bandit -r . -f json -o ${{ env.BANDIT_REPORT_NAME }}
         bandit -r . -f sarif -o bandit-sarif-report.sarif
       continue-on-error: true
     ```

6. **Upload JSON Report**:
   - Saves the Bandit JSON report as an artifact for manual review.
   ```yaml
   - name: Upload Bandit results (JSON)
     uses: actions/upload-artifact@v4
     with:
       name: bandit-json-report
       path: ${{ env.BANDIT_REPORT_NAME }}
       retention-days: 30
   ```

7. **Upload SARIF Report**:
   - Publishes the SARIF report to the GitHub Security tab.
   ```yaml
   - name: Upload vulnerability results (SARIF)
     uses: github/codeql-action/upload-sarif@v3
     if: always()
     with:
       sarif_file: 'bandit-sarif-report.sarif'
   ```

### **3. Infrastructure as Code (IaC) Analysis**
This job uses Trivy to analyze IaC files for misconfigurations and vulnerabilities.

#### **Steps**
1. **Checkout Code**:
   - Downloads the repository's contents.
   ```yaml
   - name: Checkout code
     uses: actions/checkout@v4
   ```

2. **Run Trivy in IaC Mode**:
   - Scans IaC files (e.g. Terraform, Kubernetes) using Trivy's `config` mode.
   - Generates results in **SARIF format** for integration with GitHub's Security tab.
   - Fails the job on critical or high vulnerabilities.
   ```yaml
   - name: Run Trivy vulnerability scanner in IaC mode, fail build on high/critical vulnerabilities
     uses: aquasecurity/trivy-action@master
     with:
       scan-type: 'config'
       hide-progress: true
       format: 'sarif'
       output: 'trivy-iac_sarif-report.sarif'
       exit-code: '1'
       ignore-unfixed: true
       severity: 'CRITICAL,HIGH'
   ```
   - **Oss** As of now, the `exit-code` is `0`, just to try things out.

3. **Upload SARIF Report**:
   - Publishes the SARIF report to GitHub Security tab.
   ```yaml
   - name: Upload Trivy IaC scan results (sarif)
     uses: github/codeql-action/upload-sarif@v3
     if: always()
     with:
       sarif_file: 'trivy-iac_sarif-report.sarif'
   ```
---
## **Terminology**
This section provides definition and terminology for the less-known concepts in this pipeline that would require more search

### **SARIF**
**SARIF** (Static Analysis Results Interchange Format) is a standardized file format for representing the results of static analysis tools. 
- Purpose: Trivy outputs scan results in SARIF format so they can be uploaded to GitHub’s Security tab for centralized visibility and tracking of vulnerabilities.
- SARIF reports from both `fs-scan` and `iac-scan` are combined and displayed in the **GitHub Security tab** under **Code scanning alerts**.
- Ensure workflow permissions include:
  ```yaml
  permissions:
    security-events: write
  ```

### **Artifact**
An **artifact** in this context is a file or set of files generated during a workflow and uploaded to GitHub Actions for later review or download. For example:
- In this pipeline, the Trivy JSON report is uploaded as an artifact, in the `fs-scan` job (Secret Scanning & SCA).
- The naming convention of the JSON file includes a timestamp (e.g., `trivy-fs-report-YYYY-MM-DD_HH-MM.json`)
- Artifacts are retained for a specified number of days (default: 90, but set to 30 in this case) and can be accessed through the GitHub Actions interface.

Artifacts allow you to preserve and access scan results after the workflow completes.

---

## **Future Enhancements**
The file includes placeholders for additional stages:
1. **Dynamic Application Security Testing (DAST)**: Potentially using **OWASP ZAP** for testing live applications.
2. **Container Scanning**: Using Trivy to scan Docker images for vulnerabilities.

---

## **Conclusion**
This workflow effectively integrates key security scans into the CI/CD process, ensuring high code quality and secure configurations. By addressing the suggestions above, the pipeline will be even more robust and maintainable.