<h1 align="center"> Developmi </h1>
<p align="center"><strong>Engineering that returns control, efficiency and data sovereignty to the organizations that run it.</strong></p>
<p align="center">Building secure, reproducible and production-inspired engineering projects.</p>

---

## About

**Developmi** is the technical brand of **Miguel Lozano**, Infrastructure & DevSecOps Consultant.

This organization hosts open-source projects focused on infrastructure, DevSecOps, security automation and self-hosted platforms.

The goal is simple:

* Build practical engineering tools.
* Share production-inspired architectures.
* Promote infrastructure sovereignty.
* Contribute reusable open-source components.

Each repository states its status and what was validated. Developmi is **not a company** and does **not** provide commercial support through this organization. Client-specific implementations, proprietary Infrastructure as Code, and consulting deliverables remain private. Public, reproducible labs with measured results live in [Developmi/platform-labs](https://github.com/Developmi/platform-labs), starting with [Lab 01: Hardened k3s + caddy-waf](https://github.com/Developmi/platform-labs/tree/9845561257193c5348dcfb45e48e017e7ec6d3cf/labs/01-k3s-hardened).

---

## Focus Areas

* ☁️ Cloud & Bare-Metal Infrastructure
* 🛡️ DevSecOps & NIST-aligned Hardening
* 🔥 Caddy & Coraza WAF
* 🏗️ Infrastructure as Code (OpenTofu, Ansible)
* 📦 Self-hosted Platforms & Containers (k3s, Docker Swarm, Compose)
* 📈 Observability
* 🔐 Private Mesh Networking
* 💾 Backup & Disaster Recovery

---

## Featured Projects

### 🧪 [Platform Labs](https://github.com/Developmi/platform-labs)
Reproducible infrastructure & DevSecOps labs with measured benchmarks and chaos tests.
[Lab 01 (Hardened k3s + caddy-waf)](https://github.com/Developmi/platform-labs/tree/9845561257193c5348dcfb45e48e017e7ec6d3cf/labs/01-k3s-hardened): ~21 vs ~1.7 CPU-ms/req WAF cost (with/without response-body inspection), 200 RPS at 7.04 ms p95, and `Local` vs `Cluster` `kill -9` resilience (14 vs 3 failed requests at 20 RPS).

### ⚙️ [Hardened](https://github.com/Developmi/hardened)
Ansible framework for bare metal on Debian 12 and Ubuntu 22.04 - mapped to NIST 800-53 and CIS,
Tailscale private mesh, CrowdSec, SOPS + age secrets, Molecule tested.
Validated in production on up to 2 Brain and 10 Muscle nodes across Oracle Cloud, AWS, Azure and GCP, on AMD64 and ARM64. A scale test to 3 Brain and 30 Muscle is in progress and not yet confirmed.

### 🛡️ [Caddy WAF](https://github.com/Developmi/caddy-waf)
Production-hardened Docker image - Caddy + Coraza WAF + OWASP CRS v4.29.0.
Cosign-signed, SLSA provenance, Trivy scanning, non-root (UID 1337), multi-arch amd64/arm64.

### 🖥️ [Caddy WAF UI](https://github.com/Developmi/caddy-waf-ui)
Management UI for caddy-waf. Go stdlib only, zero runtime dependencies.
Centralized control plane for WAF rules, logs and threat visibility.

### 📊 [Multitenant ELT](https://github.com/Developmi/multitenant-elt)
Multi-tenant ELT pipeline - dlt + dbt Core + PostgreSQL 16 + Metabase.
10 platform connectors, per-tenant schema isolation, Pydantic contracts, 504 automated tests passing.

### 🐾 [SOS Animales](https://github.com/Developmi/sos-animales)
Open-data platform for animal welfare in Colombia - FastAPI + PostgreSQL 17 + Valkey + HTMX.
Rootless container, rate limiting, 293 tests.

---

## Engineering Principles

Developmi projects follow a consistent engineering philosophy:

* Security by Default
* Reproducible Builds
* Infrastructure as Code
* Supply Chain Security
* Minimal Operational Complexity
* Automation First
* Semantic Versioning
* Open Standards

---

## Open Source

Open-source repositories published here represent reusable engineering components intended for the community.

Commercial implementations, customer infrastructure, and proprietary automation remain outside this organization.

---

## Philosophy

> **Security is not a feature; it is the baseline.**

---

<p align="center">
  <strong>Developmi</strong><br>
  Technical brand of <strong>Miguel Lozano</strong><br><br>
  <a href="https://developmi.com">
    <img src="https://img.shields.io/badge/Website-developmi.com-000000?style=flat-square&logo=safari&logoColor=white" alt="Website" />
  </a>
  <a href="mailto:miguel@developmi.com">
    <img src="https://img.shields.io/badge/Email-miguel@developmi.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/miguel-dev-ops/">
    <img src="https://img.shields.io/badge/LinkedIn-MiguelDevOps-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://github.com/Miguel-DevOps">
    <img src="https://img.shields.io/badge/GitHub-MiguelDevOps-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub" />
  </a>
</p>
