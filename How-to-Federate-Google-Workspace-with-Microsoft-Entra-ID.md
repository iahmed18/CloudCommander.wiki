Introduction
Hello! Ever thought about the possibility of provisioning user accounts and groups from Microsoft Entra ID to Google Workspace or Cloud Identity with ease? It’s indeed possible, and I’ve even discussed a similar approach in one of my articles. In that instance, I utilised Google Cloud Directory Sync software and established Federation between Google Workspace and Active Directory.

Today, I’m going to demonstrate how to set up Federation between Google Workspace or Cloud Identity and Microsoft Entra ID. If you’re new here and missed my earlier article on Federating Google Workspace with Active Directory, just follow this[ link ](https://mkm365.com/how-to-safeguard-your-adfs-resource-with-microsoft-entra-multifactor-authentication/)to catch up. I’d love to hear your thoughts on it!

Benefits
Federating Google Workspace with Entra ID unveils several key advantages; let’s examine them.

By integrating Google Cloud with Entra ID, employees can utilise a single credential set to access both Entra and Google Workspace applications.
Organisations can automatically provision or synchronise users and groups from Entra ID to Google Identity or Google Workspace.
One of the key benefits of this integration is the flexibility it offers. Organizations can manage Google Cloud application access directly through Entra ID, giving them full control over their applications and enhancing their operational efficiency.
Security is a top priority, and the Entra Multifactor Authentication solution ensures this. It’s available with Google Cloud and provides a secure environment for your organisation’s data.
It is not necessary to synchronize user account passwords between on-premise systems and Google Cloud in any way or form.
Entra ID can provide identity services for Google Cloud applications, even if an organisation’s environment uses Hybrid AD.
By utilising Entra ID as the identity provider, with Active Directory as the authoritative source, organisations can offer a seamless Single Sign-On experience for employees when accessing applications from on-premises, through Entra, and on Google Cloud.
Practical Example
Imagine,MyForest1, a global logistics firm based in Seattle, has integrated its Active Directory with an Entra ID Tenant via Entra Connect Sync. Their entire user base utilizes Microsoft 365 services such as Teams, email, OneDrive, and SharePoint Online.

In line with business needs, access to Google Workspace services will be provided to the sales department members. This suite encompasses Gmail, Google Drive, Google Docs, Google Sheets, Google Slides, Google Meet, and Google Forms, among others.

 Outlined below are the critical business requirements.

Onboard a new domain, “sales.myforest1.com”, for the sales department members.
Automatically provision or sync only sales department members to Google Workspace or Cloud Identity.
Sales department members should use the Microsoft Entra Multifactor Authentication solution before accessing Google Workspace application.
An email address serves as a Google Identity for accessing Google Workspace applications.
Enable Entra ID Single Sign-On features for all of them.
Before we Begin
The Hybrid Entra ID environment has been configured to support this demonstration. Furthermore, a Google Workspace account has been set up, and the domains myforest1.com and sales.myforest1.com have been registered. The Gmail service has been activated for the domain sales.myforest1.com.

The below figure shows the current high-level architecture of the actual environment.
![01](https://github.com/iahmed18/CloudCommander/assets/162884193/7b11784a-7512-4eee-8d1c-b90b4d0b79ca)

Implementation Steps
Step 1: Onboarding a New Domain
Initially, we need to register the domain sales.myforest1.com with Microsoft 365. And then, sign in to the [Google Admin Console](https://admin.google.com/ac/home?hl=en) using your Super Admin account and add the domain sales.myforest1.com.

Step 2: Create an User Account for Automatic Provisioning
Next, create a user account in Cloud Identity and assign it a Super Admin role. We will use this account for synchronisation or automatic provisioning. It is always beneficial to place this account in a separate organizational unit (OU) to prevent the default SSO policy from affecting this service account. Subsequently, enable two-step verification to safeguard this account from credential theft and malicious usage. The details of the service account are as follows.

Service Account Name : entraid-provisioning@myforest1.com
Organisational Unit Name : MyforestOne-Automation [Disable Single Sign-On to this OU)
Assigned Role : Super Admin
![02](https://github.com/iahmed18/CloudCommander/assets/162884193/02d73e58-1116-4b2e-9c76-deb10bf2c4a4)
![03](https://github.com/iahmed18/CloudCommander/assets/162884193/441b082c-de73-473d-b6e2-c35efffb35e4)

Step 3: Deploy Google Cloud app for User Provisioning
It’s time to deploy the Google Cloud Application for provisioning user accounts and groups from Entra ID to Google Workspace.
Ensure that the configuration settings comply with the instructions provided in the video as outlined below.

Name of the App: Sync Entra ID to Google Cloud
Manage->Properties
Enabled for users to sign-in : No
User assignment required : No
Visible to users : No
Manage->Provisioning->Gets Started
Change the provisioning mode from Manual to Automatic
Click Admin Credentials -> Authorize->Sign-in with SuperAdmin Account->Accept the Google Terms of Service and privacy policy-> I understand->Allow->Click Test Connection->Save
Step 4: Map User and Group by email address
We have deployed Google app for user provisioning. The next step is to map users by their email addresses, ensuring each is unique within the Microsoft Entra ID tenant.

To configure user mapping by email address, Navigate to Provisioning->Mappings->Provision Microsoft Entra ID Users->Attribute Mapping

Select the row:-
userPrincipalName->Edit->set Source Attribute to mail.
surname and set Default value if null to _.
givenName and set Default value if null to _.
Click ok->Save
![5](https://github.com/iahmed18/CloudCommander/assets/162884193/2cc3386c-2a45-4922-8658-22c42686bc54)
Step 5: Configure Microsoft Entra ID to automatically provision users to Cloud Identity or Google Workspace
Activating automatic user provisioning synchronises Entra ID user accounts with Google Cloud. New users in Entra ID are automatically added to Google Cloud. This process consists of three steps.

Step 5.1 : Define the Scope for User Synchronisation
Navigate to Manage->Users and groups->Add User/Group-> Select the group name created for Sales department members, “Sales-MyforestOne“.->Click Assign.
![6](https://github.com/iahmed18/CloudCommander/assets/162884193/cf3ae046-c286-42af-af0c-f6d80c777279)
Step 5.2 : Activate Automatic Provisioning
Go to Manage->Provisioning->Settings

Enable “Send an email notification when a failure occurs“.
Enable “Prevent accidental deletion” and set the value 200, to help avoid accidental deletions. This measure guarantees that users are not disabled or deleted unexpectedly. Any action that exceeds the set threshold will necessitate explicit authorization from an admin before the deletions can proceed.
Under Scope->Sync only assigned users and groups.
Set the Provisioning Status : On->Click Save
![image](https://github.com/iahmed18/CloudCommander/assets/162884193/a067d2a2-a844-4c97-acc4-9004a759a28a)

