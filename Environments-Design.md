# Environments Design for MVP
## Introduction
The environment design for the IE Bank App MVP focuses on creating a robust, scalable, and secure infrastructure. Leveraging Azure DevOps and DevSecOps best practices, our approach ensures optimal performance, security, and reliability. More information on security available in the security wiki.
## Deployment Strategy
* High-Level Strategy: Test Driven Development to ensure that not only our code meets all our requirements but also functionality. For more information see our [deployment strategy](https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/wiki/Application-Design#deployment-strategy).
* Continuous Integration/Continuous Deployment (CI/CD): Utilizes GitHub Actions to automate the testing, building, and deployment processes. This pipeline supports rapid iterations and consistent quality.
## Environment Design
Development Environment:
* Local development setup includes tools like Python, Flask, SQLAlchemy, and Vue.js.
* Docker is used for creating consistent development environments, mirroring production settings.

Testing Environment:
* Designed for rigorous automated and manual testing, including integration and user acceptance testing (UAT).
* Utilizes tools like Azure Monitor and Application Insights for detailed performance and operational insights.

Staging Environment:
* Serves as the pre-production environment, mirroring the production setup for final testing and client reviews.
* Enables real-world testing scenarios and performance evaluation.

Production Environment:
* Optimized for security and performance, incorporating encryption, Azure Key Vault for secrets management, and strict access controls.
* Employs Azure Web Apps for hosting, with features like auto-scaling and load balancing to ensure high availability.

## DevOps Checklist Review
* Key points from the Azure DevOps checklist are reviewed and integrated into the deployment strategy.
* Decisions made are based on ensuring scalability, security, and operational efficiency.
## DevSecOps with GitHub Security
* Security Integration in CI/CD: Incorporates security checks and vulnerability scanning within the CI/CD pipeline.
* Compliance and Security Standards: Adheres to industry security standards and compliance requirements.
* Secrets Management: Utilizes Azure Key Vault for secure handling of secrets and credentials.
## Implementation Plan
* Detailed timeline and responsibilities are outlined for the team in the DevOps board, covering the implementation of the environment setup and deployment strategy.
* Ensures a coordinated effort and timely execution of project milestones.
## References
* Review and take decisions based on [DevOps checklist - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/checklist/dev-ops)
* Review and take decisions on [DevSecOps with GitHub Security - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/devsecops-in-github)