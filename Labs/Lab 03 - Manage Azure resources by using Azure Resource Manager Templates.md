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
- Task 5: Deploy a resource by using Azure Bicep.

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
![](attachments/Pasted%20image%2020250121114707.png)![](attachments/Pasted%20image%2020250121114744.png)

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
## Task 5: Deploy a resource by using Azure Bicep

In this task, you will use a Bicep file to deploy a managed disk. Bicep is a declarative automation tool that is built on ARM templates.

1. Continue working in the **Cloud Shell** in a **Bash** session.
    
2. Locate and download the **\Allfiles\Lab03\azuredeploydisk.bicep** file.
    
3. **Upload** the bicep file to the Cloud Shell.
    
4. Select the **Editor** (curly brackets) icon and navigate to the file.
    
5. Take a minute to read through the bicep template file. Notice how the disk resource is defined.
    
6. Make the following changes:
    
    - Change the **managedDiskName** value to `Disk4`.
    - Change the **sku name** value to `StandardSSD_LRS`.
    - Change the **diskSizeinGiB** value to `32`.
7. Use **Ctrl +S** to save your changes.
    
8. Now, deploy the template.
    
    codeCopy