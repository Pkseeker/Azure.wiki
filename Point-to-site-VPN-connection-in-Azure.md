
Requirements: Remote (WFH) wants to connect Azure resources using VPN. 

Steps for access VPN:

1. Need a gateway Subnet in virtual network.
> Create a virtual Network 
> Open the virtual network and under subnet  click on +gateway sebnet

2 Create a Virtual network Gateway
> For creating new VNG choose Gateway type: VPN and VPN type Route-Based (Expressroute followed by policy-based is maily used for hybrid environment)

3 Configure the Gateway:

a) Create a group for access VPN. (users from this group can able to access VPN)
> Create a security group "VPN connect" and add owner and members who need access to VPN.

b) Give Admin consent: Copy the link for admin concent and past in the browser 
https://learn.microsoft.com/en-us/azure/vpn-gateway/openvpn-azure-ad-tenant
go down and copy the link of public and allow the concent. 
THis is for allow the application for access the azure services.

c) Point to site configuration in virtual network gateway

Add IP address pool for the VPN eg: 170.0.0.0/23

tunnel: open ssl

Authentication: choose as per the requirements. 

Tanent: https://login.microsoftonline.com/{TenantID} copy from the AZure tanent ID from the overview

Audiance: copy form the link: Azure Public: 41b23e61-6c1e-4545-b367-cd054e0ed4b4 (same for all public)

issuer: https://sts.windows.net/{TenantID}/ Copy and past tanent ID

Save the configuration.

4) Download VPN client from the same page (Point to site configuration) save in a public folder to access by users.

From the remote Laptop open the public folder and download the VPN client.

Download the Application Azure VPN and inport the file and save.

click connect and use the Azure Active directory password for access the VPN.

Walla you are connected to your Azure Tanent.

 
 