# Quick Start Guide

This guide will help you get the Linux Security Audit Project up and running in minutes.

## Table of Contents

- [Installation](#installation)
- [First Run](#first-run)
- [Basic Usage](#basic-usage)
- [Understanding Results](#understanding-results)
- [Next Steps](#next-steps)

## Installation

### Prerequisites Check

Before installing, verify you have Python 3.7 or higher:

```bash
python3 --version
```

Expected output: `Python 3.7.0` or higher

### Download the Project

#### Option 1: Git Clone (Recommended)

```bash
# Clone the repository
git clone https://github.com/Sandler73/Linux-Security-Audit-Project.git

# Navigate to the project directory
cd Linux-Security-Audit-Project

# Make the main script executable
chmod +x linux_security_audit.py
```

#### Option 2: Direct Download

```bash
# Download the repository as a ZIP file
wget https://github.com/Sandler73/Linux-Security-Audit-Project/archive/refs/heads/main.zip

# Extract the archive
unzip main.zip

# Navigate to the project directory
cd Linux-Security-Audit-Project-main

# Make the main script executable
chmod +x linux_security_audit.py
```

### Verify Installation

Check that the directory structure and modules are detected:

```bash
ls modules/ shared_components/
python3 linux_security_audit.py --list-modules
```

Expected output should show all 8 available modules:
```
Available Security Modules:
==================================================
  - CIS       : CIS Benchmarks compliance checks
  - CISA      : CISA cybersecurity guidance
  - CORE      : Core security baseline assessment
  - ENISA     : ENISA cybersecurity guidelines
  - ISO27001  : ISO/IEC 27001 controls
  - NIST      : NIST security frameworks
  - NSA       : NSA security hardening
  - STIG      : DISA STIG compliance
```

## First Run

### Quick Audit (Non-Root)

For a quick security overview without requiring root privileges:

```bash
python3 linux_security_audit.py -m Core -f Console
```

This runs the Core security module and displays results directly in the console.

**Note**: Some checks will show limited results without root access.

### Complete Audit (Root)

For a comprehensive security assessment with full capabilities:

```bash
sudo python3 linux_security_audit.py
```

This command:
- Runs **all 16 security modules** (Core, CIS, CISA, ENISA, ISO27001, NIST, NSA, STIG, ACSC, CMMC, DistBaseline, EDR, GDPR, HIPAA, PCI, SOC2)
- Generates an **interactive HTML report**
- Automatically opens the report in your default browser
- Performs **1000+ security checks**
- Takes approximately **2-5 minutes** to complete

### What You'll See

During execution, you'll see:

```
====================================================================================================
                     Linux Security Audit Script v1.1
====================================================================================================

[*] Checking prerequisites...
[+] Running as: ROOT (Full Access)
[+] Python version: 3.10.12
[+] All prerequisites met

[*] Discovering security modules...
[+] Found 16 modules: ACSC, CIS, CISA, CMMC, CORE, DISTBASELINE, EDR, ENISA, GDPR, HIPAA, ISO27001, NIST, NSA, PCI-DSS, SOC2, STIG

[*] Modules to execute: ACSC, CIS, CISA, CMMC, CORE, DISTBASELINE, EDR, ENISA, GDPR, HIPAA, ISO27001, NIST, NSA, PCI, SOC2, STIG

[*] Executing module: CIS
    Running CIS Benchmarks checks...
[+] Module CIS completed: 258 checks

[*] Executing module: CISA
    Running CISA cybersecurity guidance checks...
[+] Module CISA completed: 196 checks

... (continues for all modules)

====================================================================================================
                                 AUDIT SUMMARY
====================================================================================================
Execution Mode:  ROOT (Full Access)
Total Checks:    1174
Passed:          892
Failed:          156
Warnings:        98
Info:            28
Errors:          0
Duration:        0:03:45

====================================================================================================

[*] Generating HTML report: Security-Audit-Report-20250107-143022.html
[+] Report generated successfully
[*] Opening report in browser...

[+] Audit completed successfully!
[*] GitHub: https://github.com/Sandler73/Linux-Security-Audit-Project.git
```

## Distribution Profiles (v3.7)

If you know your target distribution, use `--profile` to filter out inapplicable categories:

```bash
# RHEL 9 / AlmaLinux 9 / Rocky 9
sudo python3 linux_security_audit.py --profile rhel9

# Ubuntu 24.04
sudo python3 linux_security_audit.py --profile ubuntu24

# See all profiles
sudo python3 linux_security_audit.py --list-profiles
```

Profiles are SUBTRACTIVE: they exclude inapplicable categories but never add or modify checks.

## Basic Usage

### Run Specific Modules

Run only the modules you need:

```bash
# Single module
sudo python3 linux_security_audit.py -m NIST

# Multiple modules (comma-separated, no spaces)
sudo python3 linux_security_audit.py -m Core,CIS,NIST

# Compliance-focused audit
sudo python3 linux_security_audit.py -m CIS,STIG,ISO27001
```

### Choose Output Format

Select the format that best suits your needs:

```bash
# Interactive HTML (default)
sudo python3 linux_security_audit.py -f HTML

# CSV for spreadsheet analysis
sudo python3 linux_security_audit.py -f CSV -o security-audit.csv

# JSON for automation/SIEM
sudo python3 linux_security_audit.py -f JSON -o security-audit.json

# XML for enterprise tools
sudo python3 linux_security_audit.py -f XML -o security-audit.xml

# Console output only (no file)
sudo python3 linux_security_audit.py -f Console
```

### Specify Output Location

Control where reports are saved:

```bash
# Save to specific directory
sudo python3 linux_security_audit.py -o /var/log/security/audit.html

# Save with custom filename
sudo python3 linux_security_audit.py -o my-audit-$(date +%Y%m%d).html

# Save to shared network location
sudo python3 linux_security_audit.py -o /mnt/security-reports/$(hostname)-audit.html
```

## Understanding Results

### HTML Report Overview

The interactive HTML report includes:

#### 1. **Summary Statistics**
At the top of the report:
- **Total Checks**: Number of security checks performed
- **Pass/Fail/Warning/Info/Error**: Breakdown by status
- **Execution Time**: How long the audit took
- **Module Coverage**: Which security frameworks were audited

#### 2. **Results Table**
Interactive table with the following columns:
- **Module**: Security framework (Core, CIS, NIST, etc.)
- **Category**: Specific area being checked
- **Status**: Pass, Fail, Warning, Info, or Error
- **Message**: Brief description of the check
- **Details**: Additional information about the finding
- **Remediation**: Commands to fix the issue
- **Timestamp**: When the check was performed

#### 3. **Interactive Features**
- **Filter by Status**: Show only Pass, Fail, Warning, Info, or Error results
- **Filter by Module**: View results from specific security frameworks
- **Search**: Find specific checks or keywords
- **Sort**: Click column headers to sort
- **Theme Toggle**: Switch between light and dark themes
- **Export**: Save selected issues to JSON for targeted remediation

### Status Meanings

| Status | Meaning | Action Required |
|--------|---------|-----------------|
| **Pass** | Security check passed successfully | None - system is compliant |
| **Fail** | Security vulnerability or misconfiguration detected | **Action Required** - Review and remediate |
| **Warning** | Potential security concern or best practice violation | **Review Recommended** - Consider remediation |
| **Info** | Informational finding about system configuration | **Awareness** - No immediate action needed |
| **Error** | Check could not be completed (permissions, missing files, etc.) | **Investigate** - May need root access or system has issues |

### Quick Interpretation

#### Good Security Posture
```
Passed:    850 (72%)
Failed:     50 (4%)
Warnings:  200 (17%)
Info:       74 (6%)
Errors:     0 (0%)
```
- High pass rate (>70%)
- Low fail rate (<10%)
- Minimal errors

#### Needs Attention
```
Passed:    400 (34%)
Failed:    500 (43%)
Warnings:  250 (21%)
Info:       24 (2%)
Errors:     0 (0%)
```
- Low pass rate (<50%)
- High fail rate (>30%)
- Immediate remediation recommended

### Console Output

When using `-f Console`, results are displayed in real-time with color coding:

- **Green**: Pass
- **Red**: Fail
- **Yellow**: Warning
- **Cyan**: Info
- **Magenta**: Error

Example:
```
[PASS]    Core - Password Policy: Password aging is configured
[FAIL]    Core - SSH Security: Root login is enabled
[WARNING] CIS - Firewall: UFW is not enabled
[INFO]    NIST - System Updates: 5 security updates available
```

## Next Steps

### 1. Review Your Results

Open the HTML report and:
- Filter for **Fail** status to see critical issues
- Review **Warning** status for best practice violations
- Check **Info** status for configuration awareness

### 2. Plan Remediation

For each failed check:
- Read the **Details** column to understand the issue
- Review the **Remediation** column for fix commands
- Assess the impact of applying the fix
- Test in a non-production environment first

### 3. Apply Fixes

You have three options:

#### Option A: Manual Remediation
Copy commands from the HTML report and run them manually:
```bash
# Example from report
sudo chmod 600 /etc/ssh/sshd_config
sudo systemctl restart sshd
```

#### Option B: Interactive Remediation
Let the script guide you through fixes:
```bash
sudo python3 linux_security_audit.py --remediate
```

#### Option C: Selective Automated Remediation
1. Open HTML report
2. Select specific issues to fix
3. Click "Export Selected" button
4. Run automated remediation:
```bash
sudo python3 linux_security_audit.py --auto-remediate --remediation-file Selected-Report.json
```

### 4. Re-audit

After applying fixes, run another audit to verify improvements:

```bash
sudo python3 linux_security_audit.py -o audit-after-fixes.html
```

Compare the before and after results to track progress.

## Common First-Run Scenarios

### Scenario 1: Quick Security Check

**Goal**: Fast overview of security posture
**Command**:
```bash
sudo python3 linux_security_audit.py -m Core -f Console
```
**Time**: ~30 seconds
**Output**: Console display with ~182 checks

### Scenario 2: Compliance Assessment

**Goal**: Generate report for compliance auditors
**Command**:
```bash
sudo python3 linux_security_audit.py -m CIS,NIST,ISO27001 -o compliance-report.html
```
**Time**: ~2 minutes
**Output**: HTML report with 500+ compliance checks

### Scenario 3: Security Baseline

**Goal**: Establish initial security baseline
**Command**:
```bash
sudo python3 linux_security_audit.py -f JSON -o baseline-$(date +%Y%m%d).json
```
**Time**: ~4 minutes
**Output**: JSON file with complete audit data for trending

### Scenario 4: Critical Systems

**Goal**: Focus on critical security controls
**Command**:
```bash
sudo python3 linux_security_audit.py -m STIG,NSA,CISA
```
**Time**: ~2 minutes
**Output**: HTML report focused on government and critical infrastructure standards

### Scenario 5: Scheduled Monitoring

**Goal**: Daily automated security monitoring
**Command** (in crontab):
```bash
0 2 * * * /usr/bin/python3 /opt/security-audit/linux_security_audit.py -f JSON -o /var/log/security/audit-$(date +\%Y\%m\%d).json
```
**Time**: Runs daily at 2 AM
**Output**: Daily JSON reports for trend analysis

## Troubleshooting First Run

### Issue: "Permission denied" errors

**Cause**: Running without sufficient privileges
**Solution**: Run with `sudo`:
```bash
sudo python3 linux_security_audit.py
```

### Issue: "Module not found" errors

**Cause**: Module files not in the same directory as main script
**Solution**: Ensure all `module_*.py` files are present:
```bash
ls -l module_*.py
```

### Issue: Report file ownership issues

**Cause**: Running with sudo creates files owned by root
**Solution**: Script automatically sets ownership to SUDO_USER when possible

### Issue: Browser doesn't open HTML report

**Cause**: No graphical environment or browser configured
**Solution**: Manually open the report:
```bash
firefox Security-Audit-Report-*.html
# or
google-chrome Security-Audit-Report-*.html
# or copy to a system with a browser
```

### Issue: "Python 3.7+ required"

**Cause**: System has older Python version
**Solution**: Upgrade Python or use a newer distribution:
```bash
# Check version
python3 --version

# If too old, consider upgrading or using alternative system
```

## Getting Help

If you encounter issues:

1. **Check the FAQ**: [Frequently Asked Questions](Frequently-Asked-Questions-(FAQ))
2. **Review Troubleshooting**: [Troubleshooting Guide](Troubleshooting-Guide)
3. **Read Full Usage Guide**: [Usage Guide](Usage-Guide)
4. **Open an Issue**: [GitHub Issues](https://github.com/Sandler73/Linux-Security-Audit-Project/issues)

## Learn More

- **[Usage Guide](Usage-Guide)**: Comprehensive usage instructions with advanced examples
- **[Output Reference](Output-Reference)**: Detailed explanation of all output formats
- **[Module Documentation](Module-Documentation)**: In-depth module details and capabilities
- **[Development Guide](Development-Guide)**: Creating custom modules and extending functionality

---

**Ready to get started?** Run your first audit:

```bash
sudo python3 linux_security_audit.py
```

[<- Back to Home](Home) | [Next: Usage Guide ->](Usage-Guide)
