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
