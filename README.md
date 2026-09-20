# Company Profile
Amana Health is a hypothetical digital health platform based in Nairobi providing rural clinics with remote patient telemetry and diagnostic monitoring. The platform processes sensitive diagnostic records, patient identities, and vitals. The engineering team is transitioning their backend from a single virtual machine to containerized microservices deployed in the cloud.

# The Problem
During an initial architecture review, the security team flagged critical exposures:
- **Secrets in Version Control:** Developers have previously committed static cloud API keys directly into repositories.
- **Vulnerable Upstream Dependencies:** The application relies on open-source libraries that are never scanned for known Common Vulnerabilities and Exposures (CVEs).
- **Unverified Container Images:** Docker images are built and pushed to registries without integrity verification, leaving them vulnerable to tampering.
- **Over-Privileged Runtimes:** Containers run as root with default kernel capabilities, creating severe risk of host compromise if an exploit occurs.
