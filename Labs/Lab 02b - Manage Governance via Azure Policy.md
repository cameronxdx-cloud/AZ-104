## Lab introduction

In this lab, you learn how to implement your organization’s governance plans. You learn how Azure policies can ensure operational decisions are enforced across the organization. You learn how to use resource tagging to improve reporting.
## Lab scenario

Your organization’s cloud footprint has grown considerably in the last year. During a recent audit, you discovered a substantial number of resources that do not have a defined owner, project, or cost center. In order to improve management of Azure resources in your organization, you decide to implement the following functionality:

- apply resource tags to attach important metadata to Azure resources
    
- enforce the use of resource tags for new resources by using Azure policy
    
- update existing resources with resource tags
    
- use resource locks to protect configured resources
## Job skills

- Task 1: Create and assign tags via the Azure portal.
- Task 2: Enforce tagging via an Azure Policy.
- Task 3: Apply tagging via an Azure Policy.
- Task 4: Configure and test resource locks.
## Task 1: Assign tags via the Azure portal

In this task, you will create and assign a tag to an Azure resource group via the Azure portal. Tags are a critical component of a governance strategy as outlined by the Microsoft Well-Architected Framework and Cloud Adoption Framework. Tags can allow you to quickly identify resource owners, sunset dates, group contacts, and other name/value pairs that your organization deems important. For this task, you assign a tag identifying the resource role (‘Infra’ for ‘Infrastructure’).

1. Sign in to the **Azure portal** - `https://portal.azure.com`.
    
2. Search for and select `Resource groups`.
    
3. From the Resource groups, select **+ Create**.
![](attachments/Pasted%20image%2020250117102117.png)