# Site Reliability Engineering (SRE) Plan

This Site Reliability Engineering (SRE) plan is designed to provide a comprehensive guide for maintaining and enhancing the reliability, performance, and cost-efficiency of Azure-based cloud infrastructure and applications. It encompasses detailed strategies for infrastructure design, monitoring, incident response, and release engineering, tailored to ensure high availability, scalability, and robustness of services. The plan outlines specific actions, tools, and practices, aligning with industry best practices and Azure's capabilities, to support the continuous delivery and stability of services across different environments.

It includes both strategies that we will implement in the long-term and those that will be released in the first version of our production code.


## Reliability Design for All Infrastructure Resources

### Azure App Service and Reliability
- **Automated Scaling**
  - Implement `Auto Scale` in Azure App Service.
  - Utilize CPU and memory-based scaling rules.
  - Test scaling under simulated load to fine-tune settings.
- **Health Checks and Load Balancing**
  - Configure Azure Traffic Manager for efficient traffic routing.
  - Set up HTTP-based health probes to monitor service endpoints.
  - Implement failover strategies for high availability.
- **Deployment Slots**
  - Use deployment slots for zero-downtime deployments.
  - Test new features in staging before swapping to production.
  - Implement A/B testing to gauge user response to new features.

### Reliability in Azure App Service
- **Auto-Healing**
  - Configure rules to restart or scale services based on performance metrics.
  - Monitor application logs for recurrent issues.
  - Automate responses to specific application errors or events.
- **Disaster Recovery**
  - Leverage Azure Site Recovery for data replication and failover.
  - Regularly test failover to a secondary region.
  - Document and rehearse disaster recovery procedures.

### Reliability and High Availability in PostgreSQL - Flexible Server
- **Standby Replicas**
  - Configure Azure Database for PostgreSQL with multiple read replicas.
  - Set up automatic failover for high availability.
  - Regularly test failover mechanisms.
- **Backup and Restore**
  - Schedule and automate database backups.
  - Test point-in-time restore processes.
  - Monitor backup and restore operations for failures or delays.

### Azure Key Vault Availability and Redundancy
- **Geo-redundancy**
  - Enable and configure geo-redundant storage for Key Vault.
  - Regularly test cross-region failover scenarios.
  - Monitor replication status and latency.
- **Access Policies and Network Security**
  - Define strict access policies based on least privilege principle.
  - Regularly audit access logs for unauthorized access attempts.
  - Implement network security rules and firewalls.

### Zone-Redundant Registry in Azure Container Registry
- **Container Image Availability**
  - Implement zone redundancy in Azure Container Registry.
  - Set up automated image replication across regions.
  - Monitor and alert on replication failures or delays.
- **Container Scanning and Versioning**
  - Regularly scan for vulnerabilities using Azure Security Center.
  - Implement semantic versioning for container images.
  - Maintain a changelog for all container image updates.

### Available Azure Services by Region Types and Categories
- **Service Selection Based on Region**
  - Evaluate Azure services based on regional availability and compliance needs.
  - Consider redundancy and disaster recovery capabilities of each service.
  - Regularly review and update the service selection based on new Azure offerings and regional expansions.
- **Cross-Region Replication**
  - Plan and implement cross-region replication for critical services.
  - Test cross-region failover processes.
  - Monitor latency and throughput of cross-region interactions.

## Capacity, Performance, and Cost Optimization Design

### Design Applications for Capacity
- **Usage Monitoring and Scaling**
  - Monitor application performance using Azure Monitor.
  - Analyze usage patterns to predict scaling needs.
  - Adjust Auto Scale settings based on predictive analysis.
- **Capacity Planning**
  - Conduct regular capacity planning sessions.
  - Review historical usage data and trend analysis.
  - Prepare for future growth with scalable Azure services.

### Azure App Service and Cost Optimization
- **Optimize Resource Utilization**
  - Analyze and adjust instance sizes and types based on performance metrics.
  - Utilize Azure Reserved Instances for long-term cost savings.
  - Monitor and optimize database performance to reduce costs.
- **Cost Management Tools**
  - Implement Azure Cost Management for tracking and analyzing expenditures.
  - Create budget alerts to manage spending proactively.
  - Regularly review cost reports and adjust resources accordingly.

### Principles of Performance Efficiency
- **Performance Benchmarking**
  - Regularly conduct performance benchmarking under various load scenarios.
  - Compare performance against industry standards and competitors.
  - Use benchmarking results to guide performance tuning.
- **Efficient Resource Allocation**
  - Allocate resources based on demand, avoiding over-provisioning.
  - Use Azure Advisor to get recommendations for resource optimization.
  - Implement scaling and provisioning scripts for automated resource management.

## Monitoring for All Infrastructure Resources and Application Code

### Send All Logs and Metrics to Log Analytics Workspace
- **Centralized Logging**
  - Aggregate logs and metrics from all Azure services into a centralized Log Analytics workspace.
  - Set up structured logging formats for consistency.
  - Implement retention policies based on compliance requirements.
- **Advanced Analytics**
  - Use Kusto Query Language (KQL) for complex log analysis.
  - Create custom queries to identify trends and anomalies.
  - Schedule regular reports for ongoing insights.

### Diagnostic Settings in Azure Monitor
- **Diagnostic Data Collection**
  - Configure Azure Monitor to collect logs, metrics, and telemetry data.
  - Define data retention policies based on legal and business requirements.
  - Regularly audit the collected data for completeness and accuracy.
- **Alerting and Notifications**
  - Create alert rules based on key performance metrics.
  - Integrate alerts with communication platforms (e.g., email, Slack).
  - Regularly review and update alert thresholds.

### Send Logs from FE and BE to Application Insights
- **Application Insights Integration**
  - Integrate Application Insights with front and backend components.
  - Track custom events and metrics relevant to the application's performance.
  - Analyze user behavior and application usage patterns.
- **Custom Telemetry and Logging**
  - Implement detailed logging for critical application workflows.
  - Log user actions and system events for audit trails.
  - Use telemetry data for root cause analysis and performance tuning.

## Incident Response

### Service Level Indicators (SLI) and Objectives (SLO)
- **Defining SLIs and SLOs**
  - Identify critical SLIs such as latency, throughput, and error rates.
  - Establish realistic and challenging SLOs for each SLI.
  - Regularly review and adjust SLOs based on changing business needs.
- **Monitoring and Alerting**
  - Use Azure Monitor to track SLI performance in real-time.
  - Configure alerts for SLO breaches or potential risks.
  - Implement automated incident response workflows.

We have set-up 11 different SLIs and SLOs, one per deployed resource: 

* alert-lemonke-asp-prod -> Alert when CPU utilization is over 80%
* alert-lemonke-asp-uat -> Alert when CPU utilization is over 80%
* alert-lemonke-be-prod -> Alert when average response time is over 200ms
* alert-lemonke-be-uat -> Alert when average response time is over 200ms
* alert-lemonke-dbsrv-prod -> Alert when CPU utilization is over 70%
* alert-lemonke-dbsrv-uat -> Alert when CPU utilization is over 70%
* alert-lemonke-dbsrv-dev -> Alert when CPU utilization is over 70%
* alert-lemonke-kv -> Alert when latency is over 100ms


## Release Engineering

### Release Engineering App Development
- **CI/CD Pipeline Optimization**
  - Continuously improve CI/CD pipelines for speed and reliability.
  - Implement automated code quality checks and security scans.
  - Ensure seamless integration between development, testing, and deployment phases.
- **Feature Flag Management**
  - Use feature flags to manage and toggle features in production.
  - Implement a robust feature flag management system.
  - Regularly audit and clean up old or unused flags.

### Continuous Integration and Deployment
- **Automated Testing in Pipelines**
  - Integrate unit, integration, and performance tests in CI/CD pipelines.
  - Automate test data generation and environment setup.
  - Track and monitor test coverage and quality metrics.
- **Environment-Specific Deployments**
  - Customize deployment scripts for each environment (dev, uat, prod).
  - Implement environment-specific configurations and parameters.
  - Ensure consistency and reproducibility across all environments.

### Testing Our App and Azure Environment
- **Load and Stress Testing**
  - Regularly conduct load and stress tests to simulate real-world traffic.
  - Analyze performance under peak load conditions.
  - Use test results to guide infrastructure scaling and optimization.
- **Security and Compliance Testing**
  - Integrate security testing tools in the deployment pipeline.
  - Conduct regular compliance checks against industry standards.
  - Document and resolve any identified vulnerabilities.

## Additional SRE Strategies

- **Single Azure Monitor Workspace**
  - Implement a unified Azure Monitor workspace for cross-environment monitoring.
  - Integrate logs and metrics from all Azure services.
  - Use workspace for centralized alerting and incident management.
- **Separate Application Insights Instances**
  - Deploy individual Application Insights instances for each environment.
  - Customize telemetry collection based on environment-specific needs.
  - Analyze environment-specific performance trends and issues.
- **Diagnostic Settings and Metrics**
  - Enable comprehensive diagnostic settings for all Azure resources.
  - Collect a wide range of metrics for performance and health monitoring.
  - Regularly review and update diagnostic settings.
- **Monitoring Workbooks**
  - Develop Azure Monitor Workbooks for data visualization.
  - Create dashboards for real-time monitoring, historical analysis, and trend identification.
  - Visualizations to include: Response Time Over Time, Error Rate Heatmaps, CPU and Memory Utilization Trends, User Traffic Patterns, and SLI/SLO Compliance Reports.
