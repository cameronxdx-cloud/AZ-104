## Lab introduction

This lab is the first of three labs that focuses on virtual networking. In this lab, you learn the basics of virtual networking and subnetting. You learn how to protect your network with network security groups and application security groups. You also learn about DNS zones and records.
## Lab scenario

Your global organization plans to implement virtual networks. The immediate goal is to accommodate all the existing resources. However, the organization is in a growth phase and wants to ensure there is additional capacity for the growth.

The **CoreServicesVnet** virtual network has the largest number of resources. A large amount of growth is anticipated, so a large address space is necessary for this virtual network.

The **ManufacturingVnet** virtual network contains systems for the operations of the manufacturing facilities. The organization is anticipating a large number of internal connected devices for their systems to retrieve data from.

## Interactive lab simulations

There are several interactive lab simulations that you might find useful for this topic. The simulation lets you to click through a similar scenario at your own pace. There are differences between the interactive simulation and this lab, but many of the core concepts are the same. An Azure subscription is not required.

- [Secure network traffic](https://mslearn.cloudguides.com/en-us/guides/AZ-900%20Exam%20Guide%20-%20Azure%20Fundamentals%20Exercise%2013). Create a virtual machine, a virtual network, and a network security group. Add network security group rules to allow and disallow traffic.
    
- [Create a simple virtual network](https://mslearn.cloudguides.com/en-us/guides/AZ-900%20Exam%20Guide%20-%20Azure%20Fundamentals%20Exercise%204). Create a virtual network with two virtual machines. Demonstrate the virtual machines can communicate.
    
- [Design and implement a virtual network in Azure](https://mslabs.cloudguides.com/guides/AZ-700%20Lab%20Simulation%20-%20Design%20and%20implement%20a%20virtual%20network%20in%20Azure). Create a resource group and create virtual networks with subnets.
    
- [Implement virtual networking](https://mslabs.cloudguides.com/en-us/guides/AZ-104%20Exam%20Guide%20-%20Microsoft%20Azure%20Administrator%20Exercise%208). Create and configure a virtual network, deploy virtual machines, configure network security groups, and configure Azure DNS.
![](attachments/Pasted%20image%2020250124142334.png)
These virtual networks and subnets are structured in a way that accommodates existing resources yet allows for the projected growth. Let’s create these virtual networks and subnets to lay the foundation for our networking infrastructure.
## Job skills

- Task 1: Create a virtual network with subnets using the portal.
- Task 2: Create a virtual network and subnets using a template.
- Task 3: Create and configure communication between an Application Security Group and a Network Security Group.
- Task 4: Configure public and private Azure DNS zones.

## Task 1: Create a virtual network with subnets using the portal

The organization plans a large amount of growth for core services. In this task, you create the virtual network and the associated subnets to accommodate the existing resources and planned growth. In this task, you will use the Azure portal.

1. Sign in to the **Azure portal** - `https://portal.azure.com`.
    
2. Search for and select `Virtual Networks`.
    
3. Select **Create** on the Virtual networks page.
    
4. Complete the **Basics** tab for the CoreServicesVnet.

![](attachments/Pasted%20image%2020250124142459.png)

5. Move to the **IP Addresses** tab.
![](attachments/Pasted%20image%2020250124142525.png)
6. Select **+ Add a subnet**. Complete the name and address information for each subnet. Be sure to select **Add** for each new subnet. Be sure to delete the default subnet - either before or after creating the other subnets.
![](attachments/Pasted%20image%2020250124142604.png)
7. To finish creating the CoreServicesVnet and its associated subnets, select **Review + create**.
    
8. Verify your configuration passed validation, and then select **Create**.
    
9. Wait for the virtual network to deploy and then select **Go to resource**.
    
10. Take a minute to verify the **Address space** and the **Subnets**. Notice your other choices in the **Settings** blade.
    
11. In the **Automation** section, select **Export template**, and then wait for the template to be generated.
    
12. **Download** the template.
    
13. Navigate on the local machine to the **Downloads** folder and **Extract all** the files in the downloaded zip file.
    
14. Before proceeding, ensure you have the **template.json** file. You will use this template to create the ManufacturingVnet in the next task.
    

## Task 2: Create a virtual network and subnets using a template

In this task, you create the ManufacturingVnet virtual network and associated subnets. The organization anticipates growth for the manufacturing offices so the subnets are sized for the expected growth. For this task, you use a template to create the resources.

1. Locate the **template.json** file exported in the previous task. It should be in your **Downloads** folder.
    
2. Edit the file using the editor of your choice. Many editors have a _change all occurrences_ feature. If you are using Visual Studio Code be sure you are working in a **trusted window** and not in the **restricted mode**. Consult the architecture diagram to verify the details.
    

### Make changes for the ManufacturingVnet virtual network

1. Replace all occurrences of **CoreServicesVnet** with `ManufacturingVnet`.
    
2. Replace all occurrences of **10.20.0.0** with `10.30.0.0`.
    

### Make changes for the ManufacturingVnet subnets

1. Change all occurrences of **SharedServicesSubnet** to `SensorSubnet1`.
    
2. Change all occurrences of **10.20.10.0/24** to `10.30.20.0/24`.
    
3. Change all occurrences of **DatabaseSubnet** to `SensorSubnet2`.
    
4. Change all occurrences of **10.20.20.0/24** to `10.30.21.0/24`.
    
5. Read back through the file and ensure everything looks correct.
    
6. Be sure to **Save** your changes.
### Make changes to the parameters file

1. Locate the **parameters.json** file exported in the previous task. It should be in your **Downloads** folder.
    
2. Edit the file using the editor of your choice.
    
3. Replace the one occurrence of **CoreServicesVnet** with `ManufacturingVnet`.
    
4. **Save** your changes.
    

### Deploy the custom template

1. In the portal, search for and select **Deploy a custom template**.
    
2. Select **Build your own template in the editor** and then **Load file**.
    
3. Select the **templates.json** file with your Manufacturing changes, then select **Save**.
    
4. Select **Review + create** and then **Create**.
    
5. Wait for the template to deploy, then confirm (in the portal) the Manufacturing virtual network and subnets were created.
![](attachments/Pasted%20image%2020250128155450.png)

## Task 3: Create and configure communication between an Application Security Group and a Network Security Group

In this task, we create an Application Security Group and a Network Security Group. The NSG will have an inbound security rule that allows traffic from the ASG. The NSG will also have an outbound rule that denies access to the internet.

### Create the Application Security Group (ASG)

1. In the Azure portal, search for and select `Application security groups`.
    
2. Click **Create** and provide the basic information.

![](attachments/Pasted%20image%2020250128155547.png)

3. Click **Review + create** and then after the validation click **Create**.
### Create the Network Security Group and associate it with CoreServicesVnet

1. In the Azure portal, search for and select `Network security groups`.
    
2. Select **+ Create** and provide information on the **Basics** tab.

![](attachments/Pasted%20image%2020250128155640.png)

3. Click **Review + create** and then after the validation click **Create**.
    
4. After the NSG is deployed, click **Go to resource**.
    
5. Under **Settings** click **Subnets** and then **Associate**.

![](attachments/Pasted%20image%2020250128155722.png)

6. Click **OK** to save the association.****

### Configure an inbound security rule to allow ASG traffic

1. Continue working with your NSG. In the **Settings** area, select **Inbound security rules**.
    
2. Review the default inbound rules. Notice that only other virtual networks and load balancers are allowed access.
    
3. Select **+ Add**.
    
4. On the **Add inbound security rule** blade, use the following information to add an inbound port rule. This rule allows ASG traffic. When you are finished, select **Add**.