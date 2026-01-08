<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Linux Security Audit Project</h1>
<p><a href="https://github.com/Sandler73/Linux-Security-Audit-Project"><img src="https://img.shields.io/badge/version-1.1-blue.svg" alt="Version"></a>
<a href="https://claude.ai/chat/LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License"></a>
<a href="https://www.python.org/"><img src="https://img.shields.io/badge/python-3.6+-blue.svg" alt="Python"></a></p>
<h2>Overview</h2>
<p>The Linux Security Audit Project is a comprehensive, modular security assessment framework designed to audit Linux systems against multiple compliance frameworks and security standards. It provides enterprise-grade security scanning capabilities with intelligent privilege detection, interactive HTML reporting, and automated remediation workflows.</p>
<h3>Key Features</h3>
<ul>
<li><strong>Multi-Framework Support</strong>: Audit against 8 different security frameworks (Core, CIS, CISA, ENISA, ISO27001, NIST, NSA, STIG)</li>
<li><strong>Comprehensive Coverage</strong>: 1000+ individual security checks across all modules</li>
<li><strong>Interactive HTML Reports</strong>: Rich, filterable reports with dark/light themes, sorting, searching, and export capabilities</li>
<li><strong>Intelligent Remediation</strong>: Interactive and automated remediation with safety confirmations and selective issue fixing</li>
<li><strong>Multi-Format Output</strong>: HTML, CSV, JSON, XML, and Console output formats</li>
<li><strong>Privilege-Aware Execution</strong>: Graceful degradation when running without root privileges</li>
<li><strong>Dynamic Module Discovery</strong>: Automatic detection and validation of security modules</li>
<li><strong>OS-Aware Checks</strong>: Distribution-specific security assessments for Debian, Ubuntu, RHEL, CentOS, Fedora, and more</li>
</ul>
<h2>Quick Navigation</h2>
<h3>Getting Started</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Quick-Start-Guide">Quick Start Guide</a></strong> - Get up and running in minutes</li>
<li><strong><a href="https://claude.ai/chat/Usage-Guide">Usage Guide</a></strong> - Comprehensive usage instructions and examples</li>
<li><strong><a href="https://claude.ai/chat/Output-Reference">Output Reference</a></strong> - Understanding report formats and data</li>
</ul>
<h3>Development &amp; Extension</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Development-Guide">Development Guide</a></strong> - Contributing and extending the framework</li>
<li><strong><a href="https://claude.ai/chat/Module-Documentation">Module Documentation</a></strong> - Detailed module API and structure</li>
<li><strong><a href="https://claude.ai/chat/Framework-Reference">Framework Reference</a></strong> - Security framework details and standards</li>
</ul>
<h3>Support &amp; Troubleshooting</h3>
<ul>
<li><strong><a href="https://claude.ai/chat/Troubleshooting-Guide">Troubleshooting Guide</a></strong> - Common issues and solutions</li>
<li><strong><a href="https://claude.ai/chat/Frequently-Asked-Questions-(FAQ)">FAQ</a></strong> - Frequently asked questions</li>
</ul>
<h2>Architecture</h2>
<h3>Core Components</h3>
<h4>Main Orchestrator (<code>linux_security_audit.py</code>)</h4>
<p>The central script that coordinates module execution, manages output generation, and handles remediation workflows. Features include:</p>
<ul>
<li>Dynamic module discovery and validation</li>
<li>Privilege detection and requirement checking</li>
<li>Multi-format report generation (HTML, CSV, JSON, XML)</li>
<li>Interactive and automated remediation engine</li>
<li>Comprehensive error handling and logging</li>
</ul>
<h4>Security Modules</h4>
<p>Eight specialized modules providing framework-specific security checks:</p>

Module | Description | Checks | Standards
-- | -- | -- | --
Core | Baseline security assessment | 150+ | Industry best practices, vendor security guides
CIS | CIS Benchmarks compliance | 200+ | CIS Benchmarks for Linux
CISA | CISA cybersecurity guidance | 140+ | CISA Known Exploited Vulnerabilities, Security Advisories
ENISA | ENISA cybersecurity guidelines | 135+ | ENISA Good Practices, EU Cybersecurity Standards
ISO27001 | ISO/IEC 27001 controls | 145+ | ISO/IEC 27001:2013/2022
NIST | NIST security frameworks | 160+ | NIST 800-53, NIST CSF 2.0, NIST 800-171
NSA | NSA security hardening | 155+ | NSA Security Configuration Guides
STIG | DISA STIG compliance | 180+ | Defense Information Systems Agency STIGs


<h3>Execution Modes</h3>
<h4>Full Privilege (Root) Mode</h4>
<p>When run with <code>sudo</code> or as root:</p>
<ul>
<li>Complete access to all security checks</li>
<li>Full remediation capabilities</li>
<li>Comprehensive system analysis</li>
<li>Access to privileged system information</li>
</ul>
<h4>Limited Privilege (Non-Root) Mode</h4>
<p>When run as a regular user:</p>
<ul>
<li>Graceful degradation of checks requiring elevated privileges</li>
<li>Read-only security assessment</li>
<li>No remediation capabilities (requires root)</li>
<li>Useful for scheduled monitoring and reporting</li>
</ul>
<h2>System Requirements</h2>
<h3>Supported Operating Systems</h3>
<ul>
<li><strong>Debian-based</strong>: Ubuntu 18.04+, Debian 9+, Linux Mint 19+, Kali Linux</li>
<li><strong>RedHat-based</strong>: RHEL 7+, CentOS 7+, Fedora 28+, Rocky Linux, AlmaLinux</li>
<li><strong>Other</strong>: SUSE/openSUSE, Arch Linux (with varying module compatibility)</li>
</ul>
<h3>Prerequisites</h3>
<ul>
<li><strong>Python</strong>: Version 3.6 or higher</li>
<li><strong>Privileges</strong>: Root/sudo access recommended for complete assessment and remediation</li>
<li><strong>Disk Space</strong>: Minimum 100MB for reports and logs</li>
<li><strong>Memory</strong>: Minimum 512MB RAM (1GB+ recommended for large audits)</li>
</ul>
<h3>Required Python Modules</h3>
<p>All required modules are part of Python's standard library:</p>
<ul>
<li><code>os</code>, <code>sys</code>, <code>json</code>, <code>csv</code>, <code>argparse</code></li>
<li><code>subprocess</code>, <code>platform</code>, <code>socket</code>, <code>datetime</code></li>
<li><code>pathlib</code>, <code>typing</code>, <code>dataclasses</code></li>
<li><code>xml.etree.ElementTree</code>, <code>html</code></li>
</ul>
<h2>Typical Workflows</h2>
<h3>Basic Security Audit</h3>
<pre><code class="language-bash"># Run complete audit with all modules
sudo python3 linux_security_audit.py

# Run specific modules
sudo python3 linux_security_audit.py -m Core,NIST,CIS

# Generate CSV report
sudo python3 linux_security_audit.py -f CSV -o security-report.csv
</code></pre>
<h3>Targeted Remediation</h3>
<pre><code class="language-bash"># 1. Run audit and generate HTML report
sudo python3 linux_security_audit.py

# 2. Review report in browser, select issues to fix

# 3. Export selected issues to JSON

# 4. Automatically remediate selected issues
sudo python3 linux_security_audit.py --auto-remediate --remediation-file Selected-Report.json
</code></pre>
<h3>Scheduled Monitoring (Non-Root)</h3>
<pre><code class="language-bash"># Regular security monitoring without root
python3 linux_security_audit.py -f JSON -o /var/log/security-audit.json

# Can be scheduled via cron for continuous monitoring
0 2 * * * /usr/bin/python3 /opt/security-audit/linux_security_audit.py -f JSON -o /var/log/audit-$(date +\%Y\%m\%d).json
</code></pre>
<h3>SIEM Integration</h3>
<pre><code class="language-bash"># Generate XML output for SIEM ingestion
sudo python3 linux_security_audit.py -f XML -o siem-feed.xml

# JSON format for API integration
sudo python3 linux_security_audit.py -f JSON -o api-feed.json
</code></pre>
<h2>Key Capabilities</h2>
<h3>Reporting Features</h3>
<ul>
<li><strong>Interactive HTML Reports</strong>: Sortable, filterable tables with search functionality</li>
<li><strong>Theme Support</strong>: Dark and light themes with smooth transitions</li>
<li><strong>Export Options</strong>: Export full reports or selected issues to JSON</li>
<li><strong>Statistics Dashboard</strong>: Visual summary of security posture</li>
<li><strong>Remediation Commands</strong>: Inline display of fix commands for each issue</li>
<li><strong>Module Categorization</strong>: Results organized by security framework</li>
</ul>
<h3>Remediation Modes</h3>
<ul>
<li><strong>Interactive Remediation</strong>: Review and approve each fix individually</li>
<li><strong>Filtered Remediation</strong>: Fix only FAIL, WARNING, or INFO status issues</li>
<li><strong>Automated Remediation</strong>: Batch fix all issues with safety confirmations</li>
<li><strong>Selective Remediation</strong>: Fix only specific issues exported from HTML report</li>
<li><strong>Dry-Run Support</strong>: Preview remediation commands before execution</li>
</ul>
<h3>Data Export Formats</h3>
<h4>HTML</h4>
<ul>
<li>Rich interactive interface with JavaScript functionality</li>
<li>Responsive design for mobile and desktop</li>
<li>Built-in filtering, sorting, and search</li>
<li>Export selected issues to JSON for targeted remediation</li>
</ul>
<h4>CSV</h4>
<ul>
<li>Structured tabular format for spreadsheet analysis</li>
<li>Compatible with Excel, Google Sheets, LibreOffice</li>
<li>Suitable for trending analysis and reporting</li>
</ul>
<h4>JSON</h4>
<ul>
<li>Structured data format for API integration</li>
<li>Includes complete audit metadata and execution info</li>
<li>Supports selective remediation workflows</li>
<li>SIEM and automation tool compatible</li>
</ul>
<h4>XML</h4>
<ul>
<li>Standards-compliant XML structure</li>
<li>Suitable for SIEM ingestion (Splunk, QRadar, etc.)</li>
<li>Enterprise security tool integration</li>
<li>Custom schema support for specific requirements</li>
</ul>
<h2>Security Considerations</h2>
<h3>Privilege Management</h3>
<ul>
<li>Script checks for required privileges before execution</li>
<li>Clear messaging about privilege requirements</li>
<li>Graceful degradation for non-privileged execution</li>
<li>No unnecessary privilege escalation</li>
</ul>
<h3>Remediation Safety</h3>
<ul>
<li>Interactive confirmations for all automated fixes</li>
<li>Preview of commands before execution</li>
<li>Backup recommendations for critical changes</li>
<li>Rollback guidance for failed remediations</li>
</ul>
<h3>Data Handling</h3>
<ul>
<li>No sensitive data logged to console</li>
<li>File permissions set appropriately (600 for reports)</li>
<li>No external network calls (fully offline operation)</li>
<li>SUDO_USER detection for proper file ownership</li>
</ul>
<h2>Performance Characteristics</h2>
<h3>Execution Time</h3>
<ul>
<li><strong>Full Audit (All Modules)</strong>: 2-5 minutes on typical systems</li>
<li><strong>Single Module</strong>: 15-45 seconds depending on module</li>
<li><strong>Core Module Only</strong>: 20-30 seconds</li>
</ul>
<h3>Resource Usage</h3>
<ul>
<li><strong>CPU</strong>: Low to moderate (single-threaded execution)</li>
<li><strong>Memory</strong>: 50-200MB depending on number of checks</li>
<li><strong>Disk I/O</strong>: Minimal (mostly read operations)</li>
<li><strong>Network</strong>: None (fully offline operation)</li>
</ul>
<h3>Scalability</h3>
<ul>
<li>Tested on systems with 1000+ users</li>
<li>Handles large filesystem hierarchies efficiently</li>
<li>Suitable for both workstations and servers</li>
<li>Can be parallelized across multiple systems</li>
</ul>
<h2>Project Structure</h2>
<pre><code>Linux-Security-Audit-Project/
├── linux_security_audit.py      # Main orchestrator script
├── module_core.py                # Core security baseline module
├── module_cis.py                 # CIS Benchmarks module
├── module_cisa.py                # CISA guidance module
├── module_enisa.py               # ENISA guidelines module
├── module_iso27001.py            # ISO27001 controls module
├── module_nist.py                # NIST frameworks module
├── module_nsa.py                 # NSA security hardening module
├── module_stig.py                # DISA STIG compliance module
├── README.md                     # Main project documentation
├── LICENSE                       # MIT License
├── SECURITY.md                   # Security policy
├── CHANGELOG.md                  # Version history
└── .gitignore                    # Git ignore rules
</code></pre>
<h2>Version Information</h2>
<p><strong>Current Version</strong>: 1.1<br>
<strong>Release Date</strong>: January 2025<br>
<strong>Python Compatibility</strong>: 3.6+<br>
<strong>License</strong>: MIT</p>
<h2>Contributing</h2>
<p>We welcome contributions! Please see the <a href="https://claude.ai/chat/Development-Guide">Development Guide</a> for:</p>
<ul>
<li>Setting up your development environment</li>
<li>Creating new security modules</li>
<li>Submitting pull requests</li>
<li>Coding standards and best practices</li>
</ul>
<h2>Support</h2>
<h3>Getting Help</h3>
<ol>
<li>Check the <a href="https://claude.ai/chat/Frequently-Asked-Questions-(FAQ)">FAQ</a> for common questions</li>
<li>Review the <a href="https://claude.ai/chat/Troubleshooting-Guide">Troubleshooting Guide</a> for known issues</li>
<li>Consult the <a href="https://claude.ai/chat/Usage-Guide">Usage Guide</a> for detailed examples</li>
<li>Open an issue on <a href="https://github.com/Sandler73/Linux-Security-Audit-Project/issues">GitHub</a></li>
</ol>
<h3>Reporting Issues</h3>
<ul>
<li><strong>Bugs</strong>: Use the GitHub issue tracker with detailed reproduction steps</li>
<li><strong>Feature Requests</strong>: Open an issue with the <code>enhancement</code> label</li>
<li><strong>Security Issues</strong>: Follow the <a href="https://github.com/Sandler73/Linux-Security-Audit-Project/blob/main/SECURITY.md">Security Policy</a></li>
</ul>
<h2>Links &amp; Resources</h2>
<ul>
<li><strong>GitHub Repository</strong>: https://github.com/Sandler73/Linux-Security-Audit-Project</li>
<li><strong>Issue Tracker</strong>: https://github.com/Sandler73/Linux-Security-Audit-Project/issues</li>
<li><strong>Wiki Home</strong>: https://github.com/Sandler73/Linux-Security-Audit-Project/wiki</li>
</ul>
<h3>Referenced Standards &amp; Frameworks</h3>
<ul>
<li><a href="https://www.cisecurity.org/cis-benchmarks/">CIS Benchmarks</a></li>
<li><a href="https://www.nist.gov/cyberframework">NIST Cybersecurity Framework</a></li>
<li><a href="https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final">NIST SP 800-53</a></li>
<li><a href="https://public.cyber.mil/stigs/">DISA STIGs</a></li>
<li><a href="https://www.nsa.gov/What-We-Do/Cybersecurity/Advisories-Technical-Guidance/">NSA Security Configuration Guides</a></li>
<li><a href="https://www.cisa.gov/news-events/cybersecurity-advisories">CISA Security Advisories</a></li>
<li><a href="https://www.iso.org/isoiec-27001-information-security.html">ISO/IEC 27001</a></li>
<li><a href="https://www.enisa.europa.eu/topics">ENISA Good Practices</a></li>
</ul>
<h2>License</h2>
<p>This project is licensed under the MIT License - see the <a href="https://github.com/Sandler73/Linux-Security-Audit-Project/blob/main/LICENSE">LICENSE</a> file for details.</p>
<hr>
<p><strong>Last Updated</strong>: January 2025<br>
<strong>Maintained By</strong>: Ryan Sandler<br>
<strong>Project Status</strong>: Active Development</p></body></html><!--EndFragment-->
</body>
</html># Linux Security Audit Project

[![Version](https://img.shields.io/badge/version-1.1-blue.svg)](https://github.com/Sandler73/Linux-Security-Audit-Project)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Python](https://img.shields.io/badge/python-3.6+-blue.svg)](https://www.python.org/)

## Overview

The Linux Security Audit Project is a comprehensive, modular security assessment framework designed to audit Linux systems against multiple compliance frameworks and security standards. It provides enterprise-grade security scanning capabilities with intelligent privilege detection, interactive HTML reporting, and automated remediation workflows.

### Key Features

- **Multi-Framework Support**: Audit against 8 different security frameworks (Core, CIS, CISA, ENISA, ISO27001, NIST, NSA, STIG)
- **Comprehensive Coverage**: 1000+ individual security checks across all modules
- **Interactive HTML Reports**: Rich, filterable reports with dark/light themes, sorting, searching, and export capabilities
- **Intelligent Remediation**: Interactive and automated remediation with safety confirmations and selective issue fixing
- **Multi-Format Output**: HTML, CSV, JSON, XML, and Console output formats
- **Privilege-Aware Execution**: Graceful degradation when running without root privileges
- **Dynamic Module Discovery**: Automatic detection and validation of security modules
- **OS-Aware Checks**: Distribution-specific security assessments for Debian, Ubuntu, RHEL, CentOS, Fedora, and more

## Quick Navigation

### Getting Started
- **[[Quick Start Guide](https://claude.ai/chat/Quick-Start-Guide)](Quick-Start-Guide)** - Get up and running in minutes
- **[[Usage Guide](https://claude.ai/chat/Usage-Guide)](Usage-Guide)** - Comprehensive usage instructions and examples
- **[[Output Reference](https://claude.ai/chat/Output-Reference)](Output-Reference)** - Understanding report formats and data

### Development & Extension
- **[[Development Guide](https://claude.ai/chat/Development-Guide)](Development-Guide)** - Contributing and extending the framework
- **[[Module Documentation](https://claude.ai/chat/Module-Documentation)](Module-Documentation)** - Detailed module API and structure
- **[[Framework Reference](https://claude.ai/chat/Framework-Reference)](Framework-Reference)** - Security framework details and standards

### Support & Troubleshooting
- **[[Troubleshooting Guide](https://claude.ai/chat/Troubleshooting-Guide)](Troubleshooting-Guide)** - Common issues and solutions
- **[[FAQ](https://claude.ai/chat/Frequently-Asked-Questions-(FAQ))](Frequently-Asked-Questions-(FAQ))** - Frequently asked questions

## Architecture

### Core Components

#### Main Orchestrator (`linux_security_audit.py`)
The central script that coordinates module execution, manages output generation, and handles remediation workflows. Features include:
- Dynamic module discovery and validation
- Privilege detection and requirement checking
- Multi-format report generation (HTML, CSV, JSON, XML)
- Interactive and automated remediation engine
- Comprehensive error handling and logging

#### Security Modules
Eight specialized modules providing framework-specific security checks:

| Module | Description | Checks | Standards |
|--------|-------------|--------|-----------|
| **Core** | Baseline security assessment | 150+ | Industry best practices, vendor security guides |
| **CIS** | CIS Benchmarks compliance | 200+ | CIS Benchmarks for Linux |
| **CISA** | CISA cybersecurity guidance | 140+ | CISA Known Exploited Vulnerabilities, Security Advisories |
| **ENISA** | ENISA cybersecurity guidelines | 135+ | ENISA Good Practices, EU Cybersecurity Standards |
| **ISO27001** | ISO/IEC 27001 controls | 145+ | ISO/IEC 27001:2013/2022 |
| **NIST** | NIST security frameworks | 160+ | NIST 800-53, NIST CSF 2.0, NIST 800-171 |
| **NSA** | NSA security hardening | 155+ | NSA Security Configuration Guides |
| **STIG** | DISA STIG compliance | 180+ | Defense Information Systems Agency STIGs |

### Execution Modes

#### Full Privilege (Root) Mode
When run with `sudo` or as root:
- Complete access to all security checks
- Full remediation capabilities
- Comprehensive system analysis
- Access to privileged system information

#### Limited Privilege (Non-Root) Mode
When run as a regular user:
- Graceful degradation of checks requiring elevated privileges
- Read-only security assessment
- No remediation capabilities (requires root)
- Useful for scheduled monitoring and reporting

## System Requirements

### Supported Operating Systems
- **Debian-based**: Ubuntu 18.04+, Debian 9+, Linux Mint 19+, Kali Linux
- **RedHat-based**: RHEL 7+, CentOS 7+, Fedora 28+, Rocky Linux, AlmaLinux
- **Other**: SUSE/openSUSE, Arch Linux (with varying module compatibility)

### Prerequisites
- **Python**: Version 3.6 or higher
- **Privileges**: Root/sudo access recommended for complete assessment and remediation
- **Disk Space**: Minimum 100MB for reports and logs
- **Memory**: Minimum 512MB RAM (1GB+ recommended for large audits)

### Required Python Modules
All required modules are part of Python's standard library:
- `os`, `sys`, `json`, `csv`, `argparse`
- `subprocess`, `platform`, `socket`, `datetime`
- `pathlib`, `typing`, `dataclasses`
- `xml.etree.ElementTree`, `html`

## Typical Workflows

### Basic Security Audit
```bash
# Run complete audit with all modules
sudo python3 linux_security_audit.py

# Run specific modules
sudo python3 linux_security_audit.py -m Core,NIST,CIS

# Generate CSV report
sudo python3 linux_security_audit.py -f CSV -o security-report.csv
```

### Targeted Remediation
```bash
# 1. Run audit and generate HTML report
sudo python3 linux_security_audit.py

# 2. Review report in browser, select issues to fix

# 3. Export selected issues to JSON

# 4. Automatically remediate selected issues
sudo python3 linux_security_audit.py --auto-remediate --remediation-file Selected-Report.json
```

### Scheduled Monitoring (Non-Root)
```bash
# Regular security monitoring without root
python3 linux_security_audit.py -f JSON -o /var/log/security-audit.json

# Can be scheduled via cron for continuous monitoring
0 2 * * * /usr/bin/python3 /opt/security-audit/linux_security_audit.py -f JSON -o /var/log/audit-$(date +\%Y\%m\%d).json
```

### SIEM Integration
```bash
# Generate XML output for SIEM ingestion
sudo python3 linux_security_audit.py -f XML -o siem-feed.xml

# JSON format for API integration
sudo python3 linux_security_audit.py -f JSON -o api-feed.json
```

## Key Capabilities

### Reporting Features
- **Interactive HTML Reports**: Sortable, filterable tables with search functionality
- **Theme Support**: Dark and light themes with smooth transitions
- **Export Options**: Export full reports or selected issues to JSON
- **Statistics Dashboard**: Visual summary of security posture
- **Remediation Commands**: Inline display of fix commands for each issue
- **Module Categorization**: Results organized by security framework

### Remediation Modes
- **Interactive Remediation**: Review and approve each fix individually
- **Filtered Remediation**: Fix only FAIL, WARNING, or INFO status issues
- **Automated Remediation**: Batch fix all issues with safety confirmations
- **Selective Remediation**: Fix only specific issues exported from HTML report
- **Dry-Run Support**: Preview remediation commands before execution

### Data Export Formats

#### HTML
- Rich interactive interface with JavaScript functionality
- Responsive design for mobile and desktop
- Built-in filtering, sorting, and search
- Export selected issues to JSON for targeted remediation

#### CSV
- Structured tabular format for spreadsheet analysis
- Compatible with Excel, Google Sheets, LibreOffice
- Suitable for trending analysis and reporting

#### JSON
- Structured data format for API integration
- Includes complete audit metadata and execution info
- Supports selective remediation workflows
- SIEM and automation tool compatible

#### XML
- Standards-compliant XML structure
- Suitable for SIEM ingestion (Splunk, QRadar, etc.)
- Enterprise security tool integration
- Custom schema support for specific requirements

## Security Considerations

### Privilege Management
- Script checks for required privileges before execution
- Clear messaging about privilege requirements
- Graceful degradation for non-privileged execution
- No unnecessary privilege escalation

### Remediation Safety
- Interactive confirmations for all automated fixes
- Preview of commands before execution
- Backup recommendations for critical changes
- Rollback guidance for failed remediations

### Data Handling
- No sensitive data logged to console
- File permissions set appropriately (600 for reports)
- No external network calls (fully offline operation)
- SUDO_USER detection for proper file ownership

## Performance Characteristics

### Execution Time
- **Full Audit (All Modules)**: 2-5 minutes on typical systems
- **Single Module**: 15-45 seconds depending on module
- **Core Module Only**: 20-30 seconds

### Resource Usage
- **CPU**: Low to moderate (single-threaded execution)
- **Memory**: 50-200MB depending on number of checks
- **Disk I/O**: Minimal (mostly read operations)
- **Network**: None (fully offline operation)

### Scalability
- Tested on systems with 1000+ users
- Handles large filesystem hierarchies efficiently
- Suitable for both workstations and servers
- Can be parallelized across multiple systems

## Project Structure

```
Linux-Security-Audit-Project/
├── linux_security_audit.py      # Main orchestrator script
├── module_core.py                # Core security baseline module
├── module_cis.py                 # CIS Benchmarks module
├── module_cisa.py                # CISA guidance module
├── module_enisa.py               # ENISA guidelines module
├── module_iso27001.py            # ISO27001 controls module
├── module_nist.py                # NIST frameworks module
├── module_nsa.py                 # NSA security hardening module
├── module_stig.py                # DISA STIG compliance module
├── README.md                     # Main project documentation
├── LICENSE                       # MIT License
├── SECURITY.md                   # Security policy
├── CHANGELOG.md                  # Version history
└── .gitignore                    # Git ignore rules
```

## Version Information

**Current Version**: 1.1  
**Release Date**: January 2025  
**Python Compatibility**: 3.6+  
**License**: MIT

## Contributing

We welcome contributions! Please see the [[Development Guide](https://claude.ai/chat/Development-Guide)](Development-Guide) for:
- Setting up your development environment
- Creating new security modules
- Submitting pull requests
- Coding standards and best practices

## Support

### Getting Help
1. Check the [[FAQ](https://claude.ai/chat/Frequently-Asked-Questions-(FAQ))](Frequently-Asked-Questions-(FAQ)) for common questions
2. Review the [[Troubleshooting Guide](https://claude.ai/chat/Troubleshooting-Guide)](Troubleshooting-Guide) for known issues
3. Consult the [[Usage Guide](https://claude.ai/chat/Usage-Guide)](Usage-Guide) for detailed examples
4. Open an issue on [[GitHub](https://github.com/Sandler73/Linux-Security-Audit-Project/issues)](https://github.com/Sandler73/Linux-Security-Audit-Project/issues)

### Reporting Issues
- **Bugs**: Use the GitHub issue tracker with detailed reproduction steps
- **Feature Requests**: Open an issue with the `enhancement` label
- **Security Issues**: Follow the [[Security Policy](https://github.com/Sandler73/Linux-Security-Audit-Project/blob/main/SECURITY.md)](https://github.com/Sandler73/Linux-Security-Audit-Project/blob/main/SECURITY.md)

## Links & Resources

- **GitHub Repository**: https://github.com/Sandler73/Linux-Security-Audit-Project
- **Issue Tracker**: https://github.com/Sandler73/Linux-Security-Audit-Project/issues
- **Wiki Home**: https://github.com/Sandler73/Linux-Security-Audit-Project/wiki

### Referenced Standards & Frameworks
- [[CIS Benchmarks](https://www.cisecurity.org/cis-benchmarks/)](https://www.cisecurity.org/cis-benchmarks/)
- [[NIST Cybersecurity Framework](https://www.nist.gov/cyberframework)](https://www.nist.gov/cyberframework)
- [[NIST SP 800-53](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)](https://csrc.nist.gov/publications/detail/sp/800-53/rev-5/final)
- [[DISA STIGs](https://public.cyber.mil/stigs/)](https://public.cyber.mil/stigs/)
- [[NSA Security Configuration Guides](https://www.nsa.gov/What-We-Do/Cybersecurity/Advisories-Technical-Guidance/)](https://www.nsa.gov/What-We-Do/Cybersecurity/Advisories-Technical-Guidance/)
- [[CISA Security Advisories](https://www.cisa.gov/news-events/cybersecurity-advisories)](https://www.cisa.gov/news-events/cybersecurity-advisories)
- [[ISO/IEC 27001](https://www.iso.org/isoiec-27001-information-security.html)](https://www.iso.org/isoiec-27001-information-security.html)
- [[ENISA Good Practices](https://www.enisa.europa.eu/topics)](https://www.enisa.europa.eu/topics)

## License

This project is licensed under the MIT License - see the [[LICENSE](https://github.com/Sandler73/Linux-Security-Audit-Project/blob/main/LICENSE)](https://github.com/Sandler73/Linux-Security-Audit-Project/blob/main/LICENSE) file for details.

---

**Last Updated**: January 2025  
**Maintained By**: Ryan Sandler  
**Project Status**: Active Development