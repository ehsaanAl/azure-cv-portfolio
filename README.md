# Azure Static Website CV Portfolio

A static HTML/CSS CV website hosted on **Azure Storage (Blob Storage static website hosting)** and deployed via the Azure CLI using Microsoft Entra ID RBAC authentication.

**Live Site:** [https://stcportfolio2026.z33.web.core.windows.net/](https://stcportfolio2026.z33.web.core.windows.net/) 

## Overview 📋

This project is a simple CV website hosted on Azure, with no web servers to manage. It also keeps track of the setup process, including how the site is secured and what to do when deployment does not go quite as planned.

## Architecture & Configuration Decisions 🧱

- **Hosting Service:** Azure Storage Account (`stcportfolio2026`) — Standard, General-purpose v2, with **Static website** hosting enabled (`$web` container).
- **Performance & Tier:** Standard / Hot access tier for regular browser reads.
- **Redundancy:** **Locally Redundant Storage (LRS)** to keep costs minimal, since source files are backed up and version-controlled in GitHub.
- **Security:**
  - Secure transfer required (HTTPS only), minimum TLS version **1.2**.
  - Anonymous blob access disabled on non-`$web` containers.
  - Data-plane uploads authenticated via **Microsoft Entra ID RBAC** (`Storage Blob Data Contributor`) using `--auth-mode login` instead of hardcoded storage account keys.
- **Privacy Hygiene:** Personal phone numbers and home addresses are intentionally excluded from the public HTML and Git repository.
- **Why Blob Storage vs. Azure Static Web Apps?** Blob Storage was chosen for hands-on practice with storage account configuration, IAM data-plane roles, and CLI-based deployments.

## Repository Structure 🏗️

```text
azure-cv-portfolio/
├── .github/
│   └── workflows/        # Optional: future GitHub Actions CI/CD workflow
├── src/
│   ├── index.html        # Main CV page
│   └── styles.css        # Stylesheet (if separate)
├── .gitignore
└── README.md