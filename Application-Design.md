# Application Design and Deployment Strategy

## Application design:
* UML diagram


* Include sequence diagram for the identified use cases

For Create Account:

For Read Account

For Delete Account:

For Edit Account: 


* Include database diagram


* Include design decisions on 12 factor app principles that apply for the MVP ([The Twelve-Factor App (12factor.net)](https://12factor.net/))

| Number | App Principles | Implementation |
|------------------|----------------|----------------|
| 1                |Codespaces|Our project thrives on a unified codebase, housed in a Git repository we all have access to. This streamlined approach facilitates smooth deployments across various stages - development, staging, and production - ensuring an efficient deployment process.|
| 2                |Dependencies|The application champions explicit dependency management. By leveraging `requirements.txt` for the backend and `package.json` for the frontend, it eliminates any hidden dependencies on system-wide packages, thereby maintaining a consistent and predictable environment through all phases of development.|
| 3                |Config|Security and flexibility are at the heart of our configuration management. Sensitive configuration data, like database URLs and API keys, are securely stowed away in environment variables. These are managed with finesse within `config.py` and `.env` files, away from the prying eyes of the main codebase.|
| 4                |Backing Services|Versatility in our backing services, including the PostgreSQL database and Azure Web Apps, is a key tenet. These services, treated as attached resources, offer the agility to be connected or disconnected seamlessly, without altering the core essence of our application’s codebase.|
| 5                |Build, release, run|Our CI/CD pipeline, powered by GitHub Actions, is a well-oiled machine that distinctly separates the build, release, and run stages. This meticulous segregation ensures that each phase - from code compilation to combining the build with the current configuration, and finally the app's execution - is executed with precision, enhancing reliability and consistency.|
| 6                |Processes|                |
| 7                |Process Binding|                |
| 8                |Concurrency|                |
| 9                |Disposability|                |
| 10               |Dev/Prod Parity|                |
| 11               |Logs|                |
| 12               |Admin Processes|                |


## Deployment strategy
* Include environment design
* Review and take decisions based on [DevOps checklist - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/checklist/dev-ops)
* Review and take decisions on [DevSecOps with GitHub Security - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/devsecops-in-github)

