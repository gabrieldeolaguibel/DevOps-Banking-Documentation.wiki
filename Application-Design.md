# Application Design and Deployment Strategy

## Application design:
* ## UML diagramas
* Class Model
<img width="446" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/bbf15c1a-bd13-4e1f-850e-706a2c6feadd">

Include sequence diagram for the identified use cases

* General Structure
<img width="271" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/b3721695-ef1d-4728-8d94-ac9268a53c99">

* For Create Account:
<img width="490" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/28992aff-a73e-4220-bb82-5d4e5eb8970f">

* For Delete Account:
<img width="288" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/604f5923-bb46-4cd6-b40a-cac54b8a2c37">


* For Edit Account: 
<img width="286" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/8ceaabaa-9d8b-4454-9c91-5405ce0871c1">



* Database diagram
<img width="259" alt="image" src="https://github.com/gabrieldeolaguibel/DevOps-Banking-Documentation/assets/117724212/7b6f1753-e9f1-4e39-b7ea-ff212a66d924">

* Include design decisions on 12 factor app principles that apply for the MVP ([The Twelve-Factor App (12factor.net)](https://12factor.net/))

| Number | App Principles | Implementation |
|------------------|----------------|----------------|
| 1                |Codespaces|Our project thrives on a unified codebase, housed in a Git repository we all have access to. This streamlined approach facilitates smooth deployments across various stages - development, staging, and production - ensuring an efficient deployment process.|
| 2                |Dependencies|The application champions explicit dependency management. By leveraging `requirements.txt` for the backend and `package.json` for the frontend, it eliminates any hidden dependencies on system-wide packages, thereby maintaining a consistent and predictable environment through all phases of development.|
| 3                |Config|Security and flexibility are at the heart of our configuration management. Sensitive configuration data, like database URLs and API keys, are securely stowed away in environment variables. These are managed with finesse within `config.py` and `.env` files, away from the prying eyes of the main codebase.|
| 4                |Backing Services|Versatility in our backing services, including the PostgreSQL database and Azure Web Apps, is a key tenet. These services, treated as attached resources, offer the agility to be connected or disconnected seamlessly, without altering the core essence of our application’s codebase.|
| 5                |Build, release, run|Our CI/CD pipeline, powered by GitHub Actions, is a well-oiled machine that distinctly separates the build, release, and run stages. This meticulous segregation ensures that each phase - from code compilation to combining the build with the current configuration, and finally the app's execution - is executed with precision, enhancing reliability and consistency.|
| 6                |Processes|Embracing statelessness, the app doesn't rely on local storage or server-specific configurations. This strategy propels its scalability and resilience, qualities that are essential in the ever-evolving cloud-based landscape.|
| 7                |Process Binding|Our application stands independent, not needing runtime injection of a web server. This adherence to the port binding principle bolsters its autonomy and ensures seamless compatibility with modern cloud-native deployment models.|
| 8                |Concurrency|The app's scalability is meticulously managed at the process level. Leveraging Azure’s robust cloud infrastructure, it adeptly scales in response to process demands, ensuring smooth handling of diverse loads and user traffic.|
| 9                |Disposability|Both the Flask backend and Vue.js frontend are engineered for rapid start-up and graceful shutdown. This design philosophy of disposability plays a crucial role in dynamic cloud environments, allowing for quick scaling or restarts without a hitch.|
| 10               |Dev/Prod Parity|We maintain a similarity across all environments – development, staging, and production. This strategic parity minimizes discrepancies that could lead to bugs, thereby streamlining maintenance and debugging processes.|
| 11               |Logs|In our world, logs are treated as transient event streams, not confined to local files. Instead, they are streamed to stdout, captured, and managed by Azure's proficient services, ensuring a streamlined log management process.|
| 12               |Admin Processes|Administrative and management tasks are executed as discrete, one-off processes within the app’s environment, courtesy of our cloud infrastructure. This approach ensures these tasks seamlessly coexist with the app’s regular operations, enhancing operational efficiency and stability.|


## Deployment strategy

* Our deployment strategy followed the following format
> * All of our deployment of cloud resources utilized the CARML library, bicep templates and github workflows.
> * We first deployed our azure infrastructure which involved a number of things including key vaults, app service plan, continaer registries, databases, database servers, and web apps for the back and front end.
> * Our backend was containerized using docker.

> * To deploy to our actual resources, we ended up doing it based on our branches, our main deploys to our production and uat environment. Our feature branches deploy directly to dev.
> * In order to push code to the main branch it needs to be reviewed by another developer with the use of pull requests and reviews.
> * If you are a verified CODEOWNER, you can create a branch that starts with feature/ and then deploy to dev directly from your branch.


* Review and take decisions based on [DevOps checklist - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/checklist/dev-ops)
* Review and take decisions on [DevSecOps with GitHub Security - Azure Architecture Center | Microsoft Learn](https://learn.microsoft.com/en-us/azure/architecture/solution-ideas/articles/devsecops-in-github)

