## Lab introduction

In this lab, you learn about role-based access control. You learn how to use permissions and scopes to control what actions identities can and cannot perform. You also learn how to make subscription management easier using management groups.

This lab requires an Azure subscription. Your subscription type may affect the availability of features in this lab. You may change the region, but the steps are written using **East US**.

## Lab scenario

To simplify management of Azure resources in your organization, you have been tasked with implementing the following functionality:

- Creating a management group that includes all your Azure subscriptions.
    
- Granting permissions to submit support requests for all subscriptions in the management group. The permissions should be limited only to:
    
    - Create and manage virtual machines
    - Create support request tickets (do not include adding Azure providers)
## Job skills

- Task 1: Implement management groups.
- Task 2: Review and assign a built-in Azure role.
- Task 3: Create a custom RBAC role.
- Task 4: Monitor role assignments with the Activity Log.

## Task 1: Implement Management Groups

In this task, you will create and configure management groups. Management groups are used to logically organize and segment subscriptions. They allow for RBAC and Azure Policy to be assigned and inherited to other management groups and subscriptions. For example, if your organization has a dedicated support team for Europe, you can organize European subscriptions into a management group to provide the support staff access to those subscriptions (without providing individual access to all subscriptions). In our scenario everyone at the Help Desk will need to create a support request across all subscriptions.

1. Sign in to the **Azure portal** - `https://portal.azure.com`.
    
2. Search for and select `Microsoft Entra ID`.
    
3. In the **Manage** blade, select **Properties**.
    
4. Review the **Access management for Azure resources** area. Ensure you can manage access to all Azure subscriptions and management groups in the tenant.
    
5. Search for and select `Management groups`.
    
6. On the **Management groups** blade, click **+ Create**.
    
7. Create a management group with the following settings. Select **Submit** when you are done.
![](attachments/Pasted%20image%2020250116140601.png)
8. **Refresh** the management group page to ensure your new management group displays. This may take a minute.
![](attachments/Pasted%20image%2020250116163830.png)

>**Note:** Did you notice the root management group? The root management group is built into the hierarchy to have all management groups and subscriptions fold up to it. This root management group allows for global policies and Azure role assignments to be applied at the directory level. After creating a management group, you would add any subscriptions that should be included in the group.

## Task 2: Review and assign a built-in Azure role

In this task, you will review the built-in roles and assign the VM Contributor role to a member of the Help Desk. Azure provides a large number of [built-in roles](https://learn.microsoft.com/azure/role-based-access-control/built-in-roles).

1. Select the **az104-mg1** management group.
    
2. Select the **Access control (IAM)** blade, and then the **Roles** tab.
    
3. Scroll through the built-in role definitions that are available. **View** a role to get detailed information about the **Permissions**, **JSON**, and **Assignments**. You will often use _owner_, _contributor_, and _reader_.
    
4. Select **+ Add**, from the drop-down menu, select **Add role assignment**.
    
5. On the **Add role assignment** blade, search for and select the **Virtual Machine Contributor**. The Virtual machine contributor role lets you manage virtual machines, but not access their operating system or manage the virtual network and storage account they are connected to. This is a good role for the Help Desk. Select **Next**.
6. On the **Members** tab, **Select Members**.
7. Search for and select the `helpdesk` group. Click **Select**.
8. Click **Review + assign** twice to create the role assignment.
9. Continue on the **Access control (IAM)** blade. On the **Role assignments** tab, confirm the **helpdesk** group has the **Virtual Machine Contributor** role.

> [!NOTE]
> 
**Note:** As a best practice always assign roles to groups not individuals.
## Task 3: Create a custom RBAC role

In this task, you will create a custom RBAC role. Custom roles are a core part of implementing the principle of least privilege for an environment. Built-in roles might have too many permissions for your scenario. We will also create a new role and remove permissions that are not necessary. Do you have a plan for managing overlapping permissions?

1. Continue working on your management group. Navigate to the **Access control (IAM)** blade.
    
2. Select **+ Add**, from the drop-down menu, select **Add custom role**.
    
3. On the Basics tab complete the configuration.
![](attachments/Pasted%20image%2020250116165139.png)
4. For **Baseline permissions**, select **Clone a role**. In the **Role to clone** drop-down menu, select **Support Request Contributor**
![](attachments/Pasted%20image%2020250116165250.png)
5. Select **Next** to move to the **Permissions** tab, and then select **+ Exclude permissions**
6. In the resource provider search field, enter `.Support` and select **Microsoft.Support**.
7. In the list of permissions, place a checkbox next to **Other: Registers Support Resource Provider** and then select **Add**. The role should be updated to include this permission as a _NotAction_.
8. On the **Assignable scopes** tab, ensure your management group is listed, then click **Next**.
9. Review the JSON for the _Actions_, _NotActions_, and _AssignableScopes_ that are customized in the role.
10. Select **Review + Create**, and then select **Create**.

> [!NOTE]
> **Note:** At this point, you have created a custom role and assigned it to the management group.

## Task 4: Monitor role assignments with the Activity Log

In this task, you view the activity log to determine if anyone has created a new role.

1. In the portal locate the **az104-mg1** resource and select **Activity log**. The activity log provides insight into subscription-level events.
    
2. Review the activites for role assignments. The activity log can be filtered for specific operations.
![](attachments/Pasted%20image%2020250116165958.png)
## Cleanup your resources

If you are working with **your own subscription** take a minute to delete the lab resources. This will ensure resources are freed up and cost is minimized. The easiest way to delete the lab resources is to delete the lab resource group.

- In the Azure portal, select the resource group, select **Delete the resource group**, **Enter resource group name**, and then click **Delete**.
- Using Azure PowerShell, `Remove-AzResourceGroup -Name resourceGroupName`.
- Using the CLI, `az group delete --name resourceGroupName`.
## Extend your learning with Copilot

Copilot can assist you in learning how to use the Azure scripting tools. Copilot can also assist in areas not covered in the lab or where you need more information. Open an Edge browser and choose Copilot (top right) or navigate to _copilot.microsoft.com_. Take a few minutes to try these prompts.

- Create two tables highlighting important PowerShell and CLI commands to get information about organization subscriptions on Azure and explain each command in the column “Explanation”.
### PowerShell Commands for Azure Subscription Information

| Command                                | Explanation                                                                                         |
|----------------------------------------|-----------------------------------------------------------------------------------------------------|
| `Get-AzureRMSubscription`              | Retrieves all the Azure subscriptions that the current account has access to.                       |
| `Get-AzSubscription`                   | Gets the subscription details including the subscription name, ID, and state.                       |
| `Select-AzureRMSubscription -SubscriptionId <SubscriptionId>` | Sets the specified Azure subscription as the current context for subsequent operations.            |
| `Get-AzureRMContext`                   | Displays the subscription and account details currently in use.                                     |
| `Get-AzContext`                        | Retrieves the current context information including the subscription and tenant ID.                 |
| `Get-AzureRmTenant`                    | Lists the Azure Active Directory tenants that are associated with the current account.              |
| `Get-AzRoleAssignment`                 | Fetches role assignments for a specified subscription or resource group.                            |
| `Get-AzResourceGroup`                  | Retrieves all resource groups within the specified subscription.                                    |

### Azure CLI Commands for Subscription Information

| Command                                | Explanation                                                                                         |
|----------------------------------------|-----------------------------------------------------------------------------------------------------|
| `az account list`                      | Lists all the subscriptions the authenticated account has access to.                                |
| `az account show`                      | Displays detailed information about the current subscription in use.                                |
| `az account set --subscription <SubscriptionNameOrId>` | Sets the specified subscription as the default for subsequent commands.                           |
| `az account get-access-token`          | Retrieves an OAuth 2.0 access token for the current account.                                        |
| `az role assignment list --assignee <UserPrincipalNameOrId>` | Lists role assignments for a specified user within the current subscription.                     |
| `az group list`                        | Fetches all resource groups within the current subscription.                                        |
| `az ad tenant list`                    | Retrieves a list of the Azure AD tenants associated with the current account.                       |
| `az role assignment list`              | Lists all role assignments within the subscription, useful for auditing permissions.               |

These commands should help you manage and audit your Azure subscriptions effectively using both PowerShell and Azure CLI.

- What is the format of the Azure RBAC JSON file?
{
  "$schema": "https://schema.management.azure.com/schemas/2018-05-01/subscriptionDeploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "metadata": {
    "_generator": {
      "name": "bicep",
      "version": "0.25.53.49325",
      "templateHash": "16704138909949665309"
    }
  },
  "parameters": {
    "actions": {
      "type": "array",
      "defaultValue": ["Microsoft.Resources/subscriptions/resourceGroups/read"],
      "metadata": {
        "description": "Array of actions for the roleDefinition"
      }
    },
    "notActions": {
      "type": "array",
      "defaultValue": [],
      "metadata": {
        "description": "Array of notActions for the roleDefinition"
      }
    },
    "roleName": {
      "type": "string",
      "defaultValue": "Custom Role - RG Reader",
      "metadata": {
        "description": "Friendly name of the role definition"
      }
    },
    "roleDescription": {
      "type": "string",
      "defaultValue": "Subscription Level Deployment of a Role Definition",
      "metadata": {
        "description": "Detailed description of the role definition"
      }
    }
  },
  "resources": [
    {
      "type": "Microsoft.Authorization/roleDefinitions",
      "apiVersion": "2018-01-01-preview",
      "name": "[parameters('roleName')]",
      "properties": {
        "roleName": "[parameters('roleName')]",
        "description": "[parameters('roleDescription')]",
        "type": "CustomRole",
        "permissions": [
          {
            "actions": "[parameters('actions')]",
            "notActions": "[parameters('notActions')]"
          }
        ],
        "assignableScopes": [
          "[subscription().id]"
        ]
      }
    }
  ]
}

- What are the basic steps for creating a custom Azure RBAC role?
- Creating a custom Azure RBAC role involves several key steps. Here's a high-level overview:

1. **Identify Role Requirements**: Determine the specific permissions your custom role needs. This includes actions the role should perform and actions it should be restricted from performing.

2. **Define the Role in JSON**: Create a JSON file that outlines the role's name, description, permissions (actions and notActions), and assignable scopes. The example I provided earlier can serve as a template.

3. **Use Azure PowerShell or Azure CLI**: Utilize Azure PowerShell or Azure CLI to create and assign the custom role. Here’s how you can do it using both methods:

### Using Azure PowerShell

```powershell
# Connect to your Azure account
Connect-AzAccount

# Create the custom role
$roleDefinition = @"
{
  "Name": "Custom Role - RG Reader",
  "Id": "<New GUID>",
  "IsCustom": true,
  "Description": "Can read resource groups.",
  "Actions": [
    "Microsoft.Resources/subscriptions/resourceGroups/read"
  ],
  "NotActions": [],
  "AssignableScopes": [
    "/subscriptions/<your-subscription-id>"
  ]
}
"@

New-AzRoleDefinition -InputFile $roleDefinition
```

### Using Azure CLI

```bash
# Log in to your Azure account
az login

# Create the custom role
az role definition create --role-definition '{
  "Name": "Custom Role - RG Reader",
  "Id": "<New GUID>",
  "IsCustom": true,
  "Description": "Can read resource groups.",
  "Actions": [
    "Microsoft.Resources/subscriptions/resourceGroups/read"
  ],
  "NotActions": [],
  "AssignableScopes": [
    "/subscriptions/<your-subscription-id>"
  ]
}'
```

4. **Test the Role**: Assign the custom role to a user or service principal and verify that the permissions are correctly applied and functioning as intended.

5. **Monitor and Update**: Regularly monitor the usage of the custom role and update its permissions as necessary to accommodate any changes in your organization's needs.

These steps should guide you through the process of creating and managing a custom Azure RBAC role. Let me know if you need more details or assistance with any specific step!
- What is the difference between Azure RBAC roles and Microsoft Entra ID roles?
Azure RBAC (Role-Based Access Control) roles and Microsoft Entra ID roles serve different purposes and operate within different scopes: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles). Here's a breakdown of their differences:

### Azure RBAC Roles
- **Purpose**: Manage access to Azure resources such as virtual machines, storage accounts, and resource groups: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).
- **Scope**: Operate within the context of Azure Resource Manager, controlling permissions for resources within Azure subscriptions and resource groups: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).
- **Examples**: Built-in roles like Owner, Contributor, Reader, and custom roles that you can define for specific needs: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).
- **Permissions**: Define what actions users can perform on Azure resources: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).

### Microsoft Entra ID Roles
- **Purpose**: Manage access to Microsoft Entra ID resources such as users, groups, and applications: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).
- **Scope**: Operate within the context of Microsoft Entra ID (formerly known as Azure Active Directory), controlling permissions for identity and access management: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).
- **Examples**: Built-in roles like Global Administrator, User Administrator, and custom roles that you can define for specific needs: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).
- **Permissions**: Define what actions users can perform on identity and access management resources: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).

In summary, **Azure RBAC roles** are focused on managing permissions for Azure resources, while **Microsoft Entra ID roles** are focused on managing permissions for identity and access management within Microsoft Entra ID: Azure roles vs. Microsoft Entra ID roles](https://www.pluralsight.com/resources/blog/cloud/azure-roles-microsoft-entra-id-roles).

Does this help clarify the differences for you?


## Learn more with self-paced training

- [Secure your Azure resources with Azure role-based access control (Azure RBAC)](https://learn.microsoft.com/training/modules/secure-azure-resources-with-rbac/). Use Azure RBAC to manage access to resources in Azure.
- [Create custom roles for Azure resources with role-based access control (RBAC)](https://learn.microsoft.com/training/modules/create-custom-azure-roles-with-rbac/). Understand the structure of role definitions for access control. Identify the role properties to use that define your custom role permissions. Create an Azure custom role and assign to a user.

## Key takeaways

Congratulations on completing the lab. Here are the main takeaways for this lab.

- Management groups are used to logically organize subscriptions.
- The built-in root management group includes all the management groups and subscriptions.
- Azure has many built-in roles. You can assign these roles to control access to resources.
- You can create new roles or customize existing roles.
- Roles are defined in a JSON formatted file and include _Actions_, _NotActions_, and _AssignableScopes_.
- You can use the Activity Log to monitor role assignments.
