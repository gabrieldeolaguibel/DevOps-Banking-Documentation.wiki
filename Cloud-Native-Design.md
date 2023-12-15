# Cloud Native Design for MVP
## Introduction
* The MVP for the IE Bank app is to develop a web application to revolutionize digital banking, focusing on secure and convenient access to banking services.
* The project adheres to cloud-native design principles, focusing on scalability, resilience, efficient resource utilization, and flexibility, crucial for modern banking applications.
## Architecture Overview
<img width="642" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/a3c33b0e-df7e-428f-be26-dd148d4e0894">

* Structure: A full-stack web application combining a Python Flask backend with a Vue.js frontend.
* Communication: RESTful APIs facilitate seamless interaction between the Flask backend and Vue.js frontend.
* Containerization: Docker containers encapsulate the backend, ensuring consistent environments across development and production.
* Hosting and Services: Utilizes Azure App Service for deploying the Dockerized backend and Azure Static Web Apps for hosting the frontend.
* Technology Stack: Use of Flask for backend API management, SQLAlchemy for database interactions, Vue.js for dynamic frontend development, Docker for containerization, and Azure for hosting and cloud services.
## Backend Design
* Dockerization of Flask Backend:
* Dockerfile Configuration: Dockerfile is created, including Python environment setup, dependencies installation, and defining the application's entry point for seamless Docker integration.
* Container Benefits: Highlights benefits like environment consistency, enhanced portability, and isolation that Docker offers, ensuring minimal discrepancies between development, staging, and production environments.
* Deployment on Azure App Service for Containers:
* Deployment Steps: Deployed using bicep infrastructure to deploy the resources first, followed by backend and frontend to ensure seamless integration.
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
* CI/CD Integration: Leverages the integration GitHub Actions for automated build and deployment processes. 
## Cloud Services Integration
* System Interaction: Frontend communicates with the Dockerized Flask backend within Azure, focusing on API interactions, data flow, and service integration.
* Azure-specific Configurations: Integrates with Azure Database Services, Azure App Service configurations, and leverages Azure-specific tools and services for enhanced performance and security.
## Implementation of Well-Architected Framework Principles
* Reliability: Followed the [checklist](https://learn.microsoft.com/en-us/azure/well-architected/reliability/checklist) trying to implement as many of the points within the resource limitations (i.e strict limitations of resources, but included RE:01 - Design your workload to align with business objectives and avoid unnecessary complexity or overhead), along with strategies for ensuring application uptime and robust error handling, specifically by using postman prior to deployment to ensure no issues with our API.
* Security: Detailed focus on user authentication security, data encryption methodologies, adherence to Azure security standards, and comprehensive strategies for managing credentials and sensitive data using Azure Key Vault.
* Cost Optimization: Strategies for utilizing Azure's scalable cloud resources, including cost-benefit analysis, resource allocation optimization, and monitoring tools to manage cloud expenditure. Aditionally, following deployment, to ensure we are using the correct sized instances, we ensured CPU usage did not exceed 80% by looking at the deployment statistics in the azure portal.
* Operational Excellence: In-depth implementation of Azure DevOps tools, covering automated pipelines, monitoring setups, and maintenance routines. Detailed description of deployment strategies mainly focusing on Test Driven Development.
* Performance Efficiency: Ensuring efficient performance, including resource utilization optimization, performance monitoring tools such as app service and [application insights](https://portal.azure.com/?websitesextension_ext=asd.featurePath%3Danalysis%2FLinuxAppDown#@teciehst.onmicrosoft.com/resource/subscriptions/e0b9cada-61bc-4b5a-bd7a-52c606726b3b/resourceGroups/aguadamillas_students_2/providers/Microsoft.Insights/components/lemonke-ai-prod/overview), and adherence to Azure performance efficiency principles.
## Implementation Plan
* Development Phases: More detail in our [sprint plan](https://dev.azure.com/gdeolaguibelieu2021/DevOpsGroupWork/_sprints/taskboard/DevOpsGroupWork%20Team/DevOpsGroupWork/Sprint%203) on our phases. Contains initial setup, through local development and testing environments, to staging and production deployments.
* Collaboration Strategy: Developed strategies for engaging with the Product Owner and development team, emphasizing Agile methodologies, iterative development, and regular feedback integration.
* Milestones: Shown in our [epics](https://dev.azure.com/gdeolaguibelieu2021/DevOpsGroupWork/_sprints/taskboard/DevOpsGroupWork%20Team/DevOpsGroupWork/Sprint%203)

## Conclusion
* The Cloud Native Design for the IE Bank MVP is a detailed plan to develop a web application for revolutionizing digital banking. The design follows cloud-native principles, ensuring scalability, resilience, and efficient resource utilization. The architecture features a Python Flask backend and a Vue.js frontend connected via RESTful APIs, with backend containerization using Docker for consistent environments across development stages. Deployment leverages Azure App Service and Azure Static Web Apps. The backend design includes detailed Dockerfile configuration and deployment steps using Azure resources, with links to relevant Azure tutorials and documentation.

* The frontend design focuses on preparing the Vue.js app for static deployment and integrating GitHub Actions for CI/CD. Cloud services integration details how the frontend and Dockerized Flask backend communicate within Azure, utilizing Azure-specific tools and services for performance and security.

* Key principles from the Microsoft Well-Architected Framework are implemented, covering reliability, security, cost optimization, operational excellence, and performance efficiency. The implementation plan includes detailed development phases, a collaboration strategy emphasizing Agile methodologies, and milestones outlined in the project's sprint plan and epics. The design is meticulous, aiming to make IE Bank the ultimate digital banking solution, combining convenience and security.