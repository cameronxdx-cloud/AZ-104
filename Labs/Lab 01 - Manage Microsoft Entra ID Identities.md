## Lab introduction
In this lab, you learn about users and groups. Users and groups are the basic building blocks for an identity solution.

## Lab scenario

Your organization is building a new lab environment for pre-production testing of apps and services. A few engineers are being hired to manage the lab environment, including the virtual machines. To allow the engineers to authenticate by using Microsoft Entra ID, you have been tasked with provisioning users and groups. To minimize administrative overhead, membership of the groups should be updated automatically based on job titles.

## Job skills

- Task 1: Create and configure user accounts.
- Task 2: Create groups and add members.

## Task 1: Create and configure user accounts

In this task, you will create and configure user accounts. User accounts will store user data such as name, department, location, and contact information.

1. Sign in to the **Azure portal** - `https://portal.azure.com`.
2. Search for and select `Microsoft Entra ID`. Microsoft Entra ID is Azure’s cloud-based identity and access management solution. Take a few minutes to familiarize yourself with some of the features listed in the left pane.
3. Select the **Overview** blade and then the **Manage tenants** tab.
4. Return to the **Entra ID** page by pressing back in the browser or selecting the option in the breadcrumb menu.
5. As you have time, explore other options such as **Licenses** and **Password reset**.
### Create a new user

1. Select **Users**, then in the **New user** drop-down select **Create new user**.
2. Create a new user with the following settings (leave others with their defaults). On the **Properties** tab notice all the different types of information that can be included in the user account.
![](attachments/Pasted%20image%2020250116122634.png)
 ![](attachments/Pasted%20image%2020250116122819.png)
3. Once you have finished reviewing, select **Review + create** and then **Create**
4. Refresh the page and confirm your new user was created.

### Invite an external user

1. In the **New user** drop-down select **Invite an external user**.
![](attachments/Pasted%20image%2020250116122948.png)
2. Move to the **Properties** tab. Complete the basic information, including these fields.
 ![](attachments/Pasted%20image%2020250116123046.png)
 ![](attachments/Pasted%20image%2020250116123152.png)
 3. Select **Review + invite**, and then **Invite**.
 4. **Refresh** the page and confirm the invited user was created. You should receive the invitation email shortly.
 ![](attachments/Pasted%20image%2020250116123321.png)

## Task 2: Create groups and add members 

In this task, you create a group account. Group accounts can include user accounts or devices. These are two basic ways members are assigned to groups: Statically and Dynamically. Static groups require administrators to add and remove members manually. Dynamic groups update automatically based on the properties of a user account or device. For example, job title.

1. In the Azure portal, search for and select `Microsoft Entra ID`. In the **Manage** blade, select **Groups**.
    
2. Take a minute to familiarize yourself with the group settings in the left pane.
    
    - **Expiration** lets you configure a group lifetime in days. After that time the group must be renewed by the owner.
    - **Naming policy** lets you configure blocked words and add a prefix or suffix to group names.
3. In the **All groups** blade, select **+ New group** and create a new group.
![](attachments/Pasted%20image%2020250116124024.png)

[!NOTE]
> **Note**: An Entra ID Premium P1 or P2 license is required for dynamic membership. If other **Membership types** are available, the options will show up in the drop-down.

4. Select **No owners selected**.
5. In the **Add owners** page, search for and **select** yourself (shown in the top right corner) as the owner. Notice you can have more than one owner.
6. Select **No members selected**.
7. In the **Add members** pane, search for and **select** the **az104-user1** and the **guest user** you invited. Add both of the users to the group.
8. Select **Create** to deploy the group.
9. . **Refresh** the page and ensure your group was created.
10. Select the new group and review the **Members** and **Owners** information.
![](attachments/Pasted%20image%2020250116124501.png)
![](attachments/Pasted%20image%2020250116124534.png)
![](attachments/Pasted%20image%2020250116124542.png)

## Key takeaways

Here are some main takeways for this lab:

- A tenant represents your organization and helps you to manage a specific instance of Microsoft cloud services for your internal and external users.
- Microsoft Entra ID has user and guest accounts. Each account has a level of access specific to the scope of work expected to be done.
- Groups combine together related users or devices. There are two types of groups including Security and Microsoft 365.
- Group membership can be statically or dynamically assigned.

[AZ-104-MicrosoftAzureAdministrator](https://microsoftlearning.github.io/AZ-104-MicrosoftAzureAdministrator/Instructions/Labs/LAB_01-Manage_Entra_ID_Identities.html)