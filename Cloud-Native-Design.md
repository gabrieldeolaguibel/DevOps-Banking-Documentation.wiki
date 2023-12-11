# Cloud Native Design for MVP
## Introduction
* The MVP for the IE Bank app is to develop a web application to revolutionize digital banking, focusing on secure and convenient access to banking services.
* The project adheres to cloud-native design principles, focusing on scalability, resilience, efficient resource utilization, and flexibility, crucial for modern banking applications.
## Architecture Overview
* Structure: A full-stack web application combining a Python Flask backend with a Vue.js frontend.
* Communication: RESTful APIs facilitate seamless interaction between the Flask backend and Vue.js frontend.
* Containerization: Docker containers encapsulate the backend, ensuring consistent environments across development and production.
* Hosting and Services: Utilizes Azure App Service for deploying the Dockerized backend and Azure Static Web Apps for hosting the frontend.
* Technology Stack: Use of Flask for backend API management, SQLAlchemy for database interactions, Vue.js for dynamic frontend development, Docker for containerization, and Azure for hosting and cloud services.
## Backend Design
* Dockerization of Flask Backend:
> * Dockerfile Configuration: Dockerfile is created, including Python environment setup, dependencies installation, and defining the application's entry point for seamless Docker integration.
> * Container Benefits: Highlights benefits like environment consistency, enhanced portability, and isolation that Docker offers, ensuring minimal discrepancies between development, staging, and production environments.
* Deployment on Azure App Service for Containers:
> * Deployment Steps: Deployed using bicep infrastructure to deploy the resources first, followed by backend and frontend to ensure seamless integration.
* [Tutorial: Publish Azure Static Web Apps using an ARM template | Microsoft Learn](https://learn.microsoft.com/en-us/azure/static-web-apps/publish-azure-resource-manager?tabs=azure-cli)
* [Build configuration for Azure Static Web Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/static-web-apps/build-configuration?tabs=github-actions#build-and-deploy)
* [Tutorial: Use GitHub Actions to deploy to an App Service custom container and connect to a database - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/app-service-sql-github-actions)
## Frontend Design
* Static Web App for Vue.js Frontend:
* Preparation Steps: Vue.js app is developed for static deployment, including build configuration, optimization techniques, and environment variable management. A number of pages are added and configured to seamlessly integrate, for more information on the interactions see the Application design wiki.
* Azure Deployment:Documentation, including setting up GitHub Actions for continuous integration and deployment.
* [Azure/static-web-apps-deploy: Enable GitHub developers to deploy to Azure Static Web Apps using GitHub Actions](https://github.com/Azure/static-web-apps-deploy)
* [Quickstart: Run a custom container on App Service - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/quickstart-custom-container?tabs=dotnet&pivots=container-linux-vscode)
* [Custom container CI/CD from GitHub Actions - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/deploy-container-github-action?tabs=service-principal)
* [Tutorial: Build and run a custom image in Azure App Service - Azure App Service | Microsoft Learn](https://learn.microsoft.com/en-us/azure/app-service/tutorial-custom-container?tabs=azure-cli&pivots=container-linux)
* [Basic web application - Azure Reference Architectures | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/web-apps/app-service/architectures/basic-web-app?tabs=cli)
* [Tutorial: Deploy a Vue app on Azure Static Web Apps | Microsoft Learn](https://learn.microsoft.com/en-us/azure/static-web-apps/deploy-vue?pivots=github)
* CI/CD Integration: Elaborates on integrating GitHub Actions for automated build and deployment processes, with references to Azure documentation for advanced configurations and troubleshooting.
## Cloud Services Integration
* System Interaction: Detailed description of how the frontend communicates with the Dockerized Flask backend within Azure, focusing on API interactions, data flow, and service integration.
* Azure-specific Configurations: In-depth details on integrating with Azure Database Services, Azure App Service configurations, and leveraging Azure-specific tools and services for enhanced performance and security.
## Implementation of Well-Architected Framework Principles
* Reliability: Implementation of Azure's load balancing, auto-scaling, and high-availability features, along with detailed strategies for ensuring application uptime and robust error handling.
* Security: Detailed focus on user authentication security, data encryption methodologies, adherence to Azure security standards, and comprehensive strategies for managing credentials and sensitive data using Azure Key Vault.
* Cost Optimization: Strategies for utilizing Azure's scalable cloud resources, including cost-benefit analysis, resource allocation optimization, and monitoring tools to manage cloud expenditure.
* Operational Excellence: In-depth implementation of Azure DevOps tools, covering automated pipelines, monitoring setups, and maintenance routines. Detailed description of deployment strategies such as blue-green deployments and canary releases.
* Performance Efficiency: Detailed approach to ensuring efficient performance, including resource utilization optimization, performance monitoring tools, and adherence to Azure performance efficiency principles.
## Implementation Plan
* Development Phases: Comprehensive plan covering all development stages, from initial setup, through local development and testing environments, to staging and production deployments.
* Collaboration Strategy: Detailed strategies for engaging with the Product Owner and development team, emphasizing Agile methodologies, iterative development, and regular feedback integration.
* Milestones: Specific milestones set for feature development, testing phases, user feedback integration, and final deployment readiness.
## Timeline and milestones.
* References
* Links to Microsoft Azure Reference Architectures and other resources used.
* Conclusion
* Summary of the cloud-native design approach.
* Expected outcomes and future steps.