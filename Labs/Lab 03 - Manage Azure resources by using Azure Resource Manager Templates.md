## Lab introduction

In this lab, you learn how to automate resource deployments. You learn about Azure Resource Manager templates and Bicep templates. You learn about the different ways of deploying the templates.

## Lab scenario

Your team wants to look at ways to automate and simplify resource deployments. Your organization is looking for ways to reduce administrative overhead, reduce human error and increase consistency.

![](attachments/Pasted%20image%2020250120121034.png)

## Job skills

- Task 1: Create an Azure Resource Manager template.
- Task 2: Edit an Azure Resource Manager template and redeploy the template.
- Task 3: Configure the Cloud Shell and deploy a template with Azure PowerShell.
- Task 4: Deploy a template with the CLI.

## Task 1: Create an Azure Resource Manager template

In this task, we will create a managed disk in the Azure portal. Managed disks are storage designed to be used with virtual machines. Once the disk is deployed you will export a template that you can use in other deployments.

1. Sign in to the **Azure portal** - `https://portal.azure.com`.
    
2. Search for and select `Disks`.
    
3. On the Disks page, select **Create**.
    
4. On the **Create a managed disk** page, configure the disk and then select **Ok**.

![](attachments/Pasted%20image%2020250120121118.png)

![](attachments/Pasted%20image%2020250121113629.png)


5. Click **Review + Create** then select **Create**.
6. Monitor the notifications (upper right) and after the deployment select **Go to resource**.
7. In the **Automation** blade, select **Export template**.
8. Take a minute to review the **Template** and **Parameters** files.
9. Click **Download** and save the templates to the local drive. This creates a compressed zipped file.
10. Use File Explorer to extract the content of the downloaded file into the **Downloads** folder on your computer. Notice there are two JSON files (template and parameters).

> [!NOTE] **Did you know?**
> You can export an entire resource group or just specific resources within that resource group.

## Task 2: Edit an Azure Resource Manager template and then redeploy the template

In this task, you use the downloaded template to deploy a new managed disk. This task outlines how to quicky and easily repeat deployments.

1. In the Azure portal, search for and select `Deploy a custom template`.
    
2. On the **Custom deployment** blade, notice there is the ability to use a **Quickstart template**. There are many built-in templates as shown in the drop-down menu.
    
3. Instead of using a Quickstart, select **Build your own template in the editor**.
    
4. On the **Edit template** blade, click **Load file** and upload the **template.json** file you downloaded to the local disk.
    
5. Within the editor pane, make these changes.
    
    - Change **disks_az104_disk1_name** to `disk_name` (two places to change)
    - Change **az104-disk1** to `az104-disk2` (one place to change)
6. Notice this is a **Standard** disk. The location is **eastus**. The disk size is **32GB**.
    
7. **Save** your changes.
    
8. Don’t forget the parameters file. Select **Edit parameters**, click **Load file** and upload the **parameters.json**.
    
9. Make this change so it matches the template file.
    
    Change **disks_az104_disk1_name** to **disk_name** (one place to change)
    
10. **Save** your changes.
    
11. Complete the custom deployment settings:

![](attachments/Pasted%20image%2020250121114601.png)

12. Select **Review + Create** and then select **Create**.
    
13. Select **Go to resource**. Verify **az104-disk2** was created.
    
14. On the **Overview** blade, select the resource group, **az104-rg3**. You should now have two disks.
    
15. In the **Settings** section, click **Deployments**.
16. Select a deployment and review the content of the **Input** and **Template** blades.

![](attachments/Pasted%20image%2020250121114707.png)

![](attachments/Pasted%20image%2020250121114744.png)


## Task 3: Configure the Cloud Shell and deploy a template with PowerShell

In this task, you work with the Azure Cloud Shell and Azure PowerShell. Azure Cloud Shell is an interactive, authenticated, browser-accessible terminal for managing Azure resources. It provides the flexibility of choosing the shell experience that best suits the way you work, either Bash or PowerShell. In this task, you use PowerShell to deploy a template.

1. Select the **Cloud Shell** icon in the top right of the Azure Portal. Alternately, you can navigate directly to `https://shell.azure.com`.
2. ![](attachments/Pasted%20image%2020250124130248.png)
3. On the **Getting started** screen select **Mount storage account**, select your **Storage account subscription**, and then select **Apply**.
4. Select **I want to create a storage account** and then **Next**. Complete the **Create storage account** information. 

![](attachments/Pasted%20image%2020250124130335.png)

5. When completed select **Create**.
6. ![](attachments/Pasted%20image%2020250124131957.png)

7. Select **Settings** (top bar) and then **Go to classic version**.
8. Select the **Upload/Download files** icon (top bar) and then select **Upload**.
9. Upload both the template and parameters files from the **Downloads** directory.
10. Select the **Editor (curly brackets)** icon and navigate to the template JSON file on the left in the navigation pane.
11. Make a change. For example, change the disk name to **az104-disk3**. Use **Ctrl+S** to save your changes.
12. To deploy to a resource group, use **New-AzResourceGroupDeployment**.


> [!NOTE] **New-AzResourceGroupDeployment**
> New-AzResourceGroupDeployment -ResourceGroupName az104-rg3 -TemplateFile template.json -TemplateParameterFile parameters.json

12. Ensure the command completes and the ProvisioningState is **Succeeded**
13. Confirm the disk was created.

> [!NOTE] Title
> Get-AzDisk

## Task 4: Deploy a template with the CLI

1. Continue in the **Cloud Shell** select **Bash**. **Confirm** your choice.
    
2. Verify your files are available in the Cloud Shell storage. If you completed the previous task your template files should be available.

> [!NOTE] Shell
>ls
3. Select the **Editor** (curly brackets) icon and navigate to the template JSON file.
    
4. Make a change. For example, change the disk name to **az104-disk4**. Use **Ctrl+S** to save your changes.
5. To deploy to a resource group, use **az deployment group create**.


> [!NOTE] Shell
> az deployment group create --resource-group az104-rg3 --template-file template.json --parameters parameters.json

 6. Ensure the command completes and the ProvisioningState is **Succeeded**.
    
7. Confirm the disk was created.


> [!NOTE] Shell
> az disk list --output table

![](attachments/Pasted%20image%2020250124134217.png)

## Cleanup your resources

If you are working with **your own subscription** take a minute to delete the lab resources. This will ensure resources are freed up and cost is minimized. The easiest way to delete the lab resources is to delete the lab resource group.

- In the Azure portal, select the resource group, select **Delete the resource group**, **Enter resource group name**, and then click **Delete**.
- Using Azure PowerShell, `Remove-AzResourceGroup -Name resourceGroupName`.
- Using the CLI, `az group delete --name resourceGroupName`.

## Extend your learning with Copilot

Copilot can assist you in learning how to use the Azure scripting tools. Copilot can also assist in areas not covered in the lab or where you need more information. Open an Edge browser and choose Copilot (top right) or navigate to _copilot.microsoft.com_. Take a few minutes to try these prompts.

- What is the format of the Azure Resource Manager template file? Explain each component with examples.
- How do I use an existing Azure Resource Manager template?
- Compare and contrast Azure Resource Manager templates and Azure Bicep templates.

# Answers:
### Azure Resource Manager (ARM) Template File Format

An ARM template is a JSON file that defines the infrastructure and configuration for your project. Here's the basic structure of an ARM template:

```json
{
  "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentTemplate.json#",
  "contentVersion": "1.0.0.0",
  "parameters": {
    // Parameters go here
  },
  "variables": {
    // Variables go here
  },
  "functions": {
    // Functions go here
  },
  "resources": [
    // Resources go here
  ],
  "outputs": {
    // Outputs go here
  }
}
```

#### Components Explained:
- **$schema**: Specifies the location of the JSON schema file that describes the version of the template language.
- **contentVersion**: Indicates the version of the template.
- **parameters**: Defines input values for the template.
- **variables**: Stores values that can be reused throughout the template.
- **functions**: Contains reusable functions that can be used within the template.
- **resources**: Lists the resources to be deployed.
- **outputs**: Provides values that can be retrieved after deployment.

### Using an Existing Azure Resource Manager Template

To use an existing ARM template, you can follow these steps:

1. **Export the Template**: If you're starting with existing resources, you can export a template from the Azure portal. This will give you a JSON file that you can modify.
2. **Modify the Template**: Open the exported template in a JSON editor (like Visual Studio Code with the Azure Resource Manager Tools extension) and make any necessary changes.
3. **Deploy the Template**: Use Azure CLI, PowerShell, or the Azure portal to deploy the modified template.

### Comparing ARM Templates and Bicep Templates

**ARM Templates**:
- Written in JSON.
- Can be verbose and complex.
- Suitable for users familiar with JSON and infrastructure as code.

**Bicep Templates**:
- Uses a domain-specific language that is more concise and easier to read.
- Automatically converted to JSON during deployment.
- Provides better authoring experience with features like IntelliSense and syntax validation.

In summary, Bicep offers a simpler syntax and better authoring experience compared to ARM templates, but both achieve the same goal of defining and deploying Azure resources.

Would you like more detailed examples or further assistance with any of these topics?

## Learn more with self-paced training

- [Deploy Azure infrastructure by using JSON ARM templates](https://learn.microsoft.com/training/modules/create-azure-resource-manager-template-vs-code/). Write JSON Azure Resource Manager templates (ARM templates) by using Visual Studio Code to deploy your infrastructure to Azure consistently and reliably.
- [Review the features and tools for Azure Cloud Shell](https://learn.microsoft.com/training/modules/review-features-tools-for-azure-cloud-shell/). Cloud Shell features and tools.
- [Manage Azure resources with Windows PowerShell](https://learn.microsoft.com/training/modules/manage-azure-resources-windows-powershell/). This module explains how to install the necessary modules for cloud services management and use PowerShell commands to perform simple administrative tasks on cloud resources like Azure virtual machines, Azure subscriptions and Azure storage accounts.
- [Introduction to Bash](https://learn.microsoft.com/training/modules/bash-introduction/). Use Bash to manage IT infrastructure.
- [Build your first Bicep template](https://learn.microsoft.com/training/modules/build-first-bicep-template/). Define Azure resources within a Bicep template. Improve the consistency and reliability of your deployments, reduce the manual effort required, and scale your deployments across environments. Your template will be flexible and reusable by using parameters, variables, expressions, and modules.

## Key takeaways

Congratulations on completing the lab. Here are the main takeaways for this lab.

- Azure Resource Manager templates let you deploy, manage, and monitor all the resources for your solution as a group, rather than handling these resources individually.
- An Azure Resource Manager template is a JavaScript Object Notation (JSON) file that lets you manage your infrastructure declaratively rather than with scripts.
- Rather than passing parameters as inline values in your template, you can use a separate JSON file that contains the parameter values.
- Azure Resource Manager templates can be deployed in a variety of ways including the Azure portal, Azure PowerShell, and CLI.
- Bicep is an alternative to Azure Resource Manager templates. Bicep uses a declarative syntax to deploy Azure resources.
- Bicep provides concise syntax, reliable type safety, and support for code reuse. Bicep offers a first-class authoring experience for your infrastructure-as-code solutions in Azure.