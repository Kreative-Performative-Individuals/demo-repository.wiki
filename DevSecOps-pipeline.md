### **Documentation for Security Scan Pipeline**

The `devsecops.yml` file implements a GitHub Actions workflow for **security scanning** as part of a DevSecOps pipeline. This workflow is designed to integrate **Secret Scanning**, **Software Component Analysis (SCA)**, and **Infrastructure as Code (IaC) scanning** into the CI/CD process.

## **DevSecOps Pipeline**
The following image sumamrizes what a DevSecOps pipeline looks like

---

## **Overview**

### **Workflow Name**: `Security Scan Pipeline`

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

---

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
       skip-setup-trivy: true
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

## **Future Enhancements**
The file includes placeholders for additional stages:
1. **Static Application Security Testing (SAST)**: Potentially using **Bandit** for Python code analysis.
2. **Dynamic Application Security Testing (DAST)**: Potentially using **OWASP ZAP** for testing live applications.
3. **Container Scanning**: Using Trivy to scan Docker images for vulnerabilities.

---

## **Suggestions for Improvement**
1. **Use Specific Action Versions**:
   - Replace `master` with a specific version (e.g., `@0.28.0`) for Trivy to ensure consistency and avoid unexpected changes.
   
2. **Create `trivy.yaml` Configuration**:
   - Customize scan behavior (e.g., exclude directories, adjust severity thresholds).
   - Example:
     ```yaml
     config:
       ignore-unfixed: true
       include:
         - "**/*.yaml"
         - "**/*.tf"
       severity: ["CRITICAL", "HIGH"]
     ```

3. **Document Each Step**:
   - Add comments in the file to describe each step’s purpose.

4. **Review Scheduled Trigger**:
   - Enable the weekly scan to catch vulnerabilities even when there are no commits.

---

## **Conclusion**
This workflow effectively integrates key security scans into the CI/CD process, ensuring high code quality and secure configurations. By addressing the suggestions above, the pipeline will be even more robust and maintainable.