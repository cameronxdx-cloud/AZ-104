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
4. Select **Next: Tags** and create a new tag.
![](attachments/Pasted%20image%2020250117112347.png)
![](attachments/Pasted%20image%2020250117112355.png)

## Task 2: Enforce tagging via an Azure Policy

In this task, you will assign the built-in _Require a tag and its value on resources_ policy to the resource group and evaluate the outcome. Azure Policy can be used to enforce configuration, and in this case, governance, to your Azure resources.

1. In the Azure portal, search for and select `Policy`.
    
2. In the **Authoring** blade, select **Definitions**. Take a moment to browse through the list of [built-in policy definitions](https://learn.microsoft.com/azure/governance/policy/samples/built-in-policies) that are available for you to use. Notice you can also search for a definition.[![Screenshot of the policy definition.](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/media/az104-lab02b-policytags.png)](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/media/az104-lab02b-policytags.png)
    
3. Click the entry representing the **Require a tag and its value on resources** built-in policy. Take a minute to review the definition.
    
4. On the **Require a tag and its value on resources** built-in policy definition blade, click **Assign**.
    
5. Specify the **Scope** by clicking the ellipsis button and selecting the following values. Click **Select** when you are done.
![](attachments/Pasted%20image%2020250117113606.png)
6. Configure the **Basics** properties of the assignment by specifying the following settings (leave others with their defaults):
![](attachments/Pasted%20image%2020250117113639.png)![](attachments/Pasted%20image%2020250117113654.png)
7. Click **Next** and set **Parameters** to the following values:
![](attachments/Pasted%20image%2020250117113735.png)
![](attachments/Pasted%20image%2020250117113745.png)
8. Click **Next** and review the **Remediation** tab. Leave the **Create a Managed Identity** checkbox unchecked.
    
9. Click **Review + Create** and then click **Create**.
10. In the portal, search for and select `Storage Account`, and select **+ Create**.
11. On the **Basics** tab of the **Create storage account** blade, complete the configuration.
![](attachments/Pasted%20image%2020250117113933.png)
12. Select **Review** and then click **Create**.
    
13. You should receive a **Validation failed** message. View the message to identify the reason for the failure. Verify the error message states that the resource deployment was disallowed by the policy.
![](attachments/Pasted%20image%2020250117114901.png)
![](attachments/Pasted%20image%2020250117114911.png)

## Task 3: Apply tagging via an Azure policy

In this task, we will use the new policy definition to remediate any non-compliant resources. In this scenario, we will make any child resources of a resource group inherit the **Cost Center** tag that was defined on the resource group.

1. In the Azure portal, search for and select `Policy`.
    
2. In the **Authoring** section, click **Assignments**.
    
3. In the list of assignments, click the ellipsis icon in the row representing the **Require Cost Center tag with Default value** policy assignment and use the **Delete assignment** menu item to delete the assignment.
    
4. Click **Assign policy** and specify the **Scope** by clicking the ellipsis button and selecting the following values:
![](attachments/Pasted%20image%2020250117115614.png)
5. To specify the **Policy definition**, click the ellipsis button and then search for and select
![](attachments/Pasted%20image%2020250117115707.png)
6. Select **Add** and then configure the remaining **Basics** properties of the assignment.
![](attachments/Pasted%20image%2020250117115730.png)
7. Click **Next** twice and set **Parameters** to the following values:
![](attachments/Pasted%20image%2020250117115749.png)
8. Click **Next** and, on the **Remediation** tab, configure the following settings (leave others with their defaults):
![](attachments/Pasted%20image%2020250117115806.png)