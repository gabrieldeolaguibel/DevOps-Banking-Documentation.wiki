# GitHub Advanced Security Implementation

## Introduction
- **Overview of the Project:** This project aims to enhance the security of our software development lifecycle, focusing on the integration and hardening of GitHub workflows and repositories.
- **Objectives and Scope:** The primary objective is to implement GitHub Advanced Security features, including CodeQL integration for our Vue.js frontend and Python backend, and the adoption of OSSF Scorecard for workflow security.

## Collaboration with the Architect
- **Methods of Collaboration:** Regular meetings and collaborative sessions via Slack and Zoom, alongside shared documentation on Confluence.
- **Design and Review Process:** The design process will involve iterative reviews of security practices, with a focus on aligning with industry best practices and compliance requirements.

## Best Practices for GitHub Workflow Security Hardening
- **Key Topics Overview:** Topics include securing GitHub Actions, managing access controls, and safeguarding codebases against vulnerabilities.
- **Security Hardening Strategies:** Strategies will include the implementation of stringent access controls, regular audits, and the integration of automated security scanning tools.
- **Reference:** [Security hardening for GitHub Actions](https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions)


## CodeQL Integration for Frontend and Backend
### Frontend (Vue.js) Integration
- **Integration Steps:** Integration involves setting up CodeQL in the GitHub Actions pipeline, configuring it to scan pull requests and commits.
- **Configuration and Setup:** Custom rules tailored to Vue.js specifics will be implemented.
- **Reference:** [Configuring default setup for code scanning](https://docs.github.com/en/code-security/secure-coding/configuring-code-scanning)
<img width="1118" alt="Screenshot 2023-12-15 at 16 17 38" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/85930577/0ce5b301-ab09-482c-af71-92eef6534fb8">


### Backend (Python) Integration
- **Integration Steps:** CodeQL will be integrated similarly for the Python backend, with a focus on identifying Python-specific vulnerabilities.
- **Configuration and Setup:** The setup will include Python package scanning and dependency checks.
- **Reference:** [About code scanning with CodeQL](https://docs.github.com/en/code-security/secure-coding/about-code-scanning-with-codeql)

## OSSF Scorecard Implementation
- **Integration Process:** The OSSF Scorecard will be implemented within the CI/CD pipeline to assess the security posture of our repositories continuously.
- **Use Cases and Benefits:** The Scorecard will help in identifying common security issues and ensuring compliance with best practices.
<img width="1118" alt="Screenshot 2023-12-15 at 16 18 58" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/85930577/3c895999-41fa-465a-b156-1d1a914a25af">
- **Reference:** [OSSF Scorecard action](https://github.com/marketplace/actions/ossf-scorecard-action)

## Monitoring Changes with CODEOWNERS
- **Setting Up CODEOWNERS:** We will define CODEOWNERS file to specify individuals responsible for different code segments in the repository.
- **Monitoring and Review Process:** Changes to critical code parts will require approval from respective code owners, ensuring oversight and accountability.
- **Reference:** [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

### Application of Five Key SAFECode Practices

**Defining and Managing Application Security Controls**: We emphasize the identification and management of Application Security Controls (ASCs), which are critical for a robust secure software development program. This involves active supervision of these controls.

**Emphasizing Secure Design and Threat Modeling**: Our approach integrates threat modeling with secure design principles. This helps in recognizing necessary security features for data protection and fulfilling user needs. We focus on:
- Implementing Secure Design Principles
- Engaging in PASTA Threat Modeling
- Crafting an Encryption Strategy
- Standardizing Identity and Access Management
- Setting Log Requirements and Audit Practices

**Adopting Secure Coding Practices**: Our objective in software development is to significantly reduce unintentional security vulnerabilities at the code level. This involves:
- Establishing Coding Standards and Conventions
- Employing Safe Functions
- Utilizing Code Analysis Tools for Security Detection
- Ensuring Early and Safe Data Handling
- Effective Error Handling
- Managing Security Risks in Third-party Components

**Testing and Validation for Security**: We use security testing as a critical tool to find and address product weaknesses, guiding our security efforts and decisions on third-party components integration.

**Handling Security Findings**: Beyond identifying weaknesses through secure development practices, we prioritize rectifying these issues to enhance our product's security posture. This involves defining a Severity Risk Acceptance Process.

### 8. Enhancing Infrastructure Security and Pipeline Safety

Our collaboration with infrastructure developers, architects, and full-stack developers has been pivotal. We focused on configuring key vaults, securing secrets, and ensuring adherence to coding best practices.

### 9. Resource Monitoring with Microsoft Defender for Cloud

To mitigate risks in software management, we conducted thorough health checks on each resource. This included utilizing Microsoft Defender for Cloud for diagnostics and log analysis. Quick responses to vulnerabilities and health concerns were made to maintain resource integrity. Monitored resources included:
- Azure App Service
- Key Vault
- PostgreSQL Database
- Azure Container Registry

### 10. Implementing OpenSSF Guidelines

We integrated five key OpenSSF guides into our Software Development Life Cycle (SDLC) for enhanced software resilience and attack resistance:
- Monitoring vulnerabilities with dependabot and GitHub features
- Keeping dependencies updated and avoiding obsolete software
- Preventing the push of secrets and credentials to repositories
- Prioritizing Safe Design
- Applying SAFECode's Fundamental Practices for Secure Software Development
