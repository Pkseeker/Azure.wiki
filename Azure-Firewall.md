Requremets: As the company grows, user consume lots of unnecessary network resources by downloading movies and other stuf, this leads to security consurn as well, so the company decide to implant firewall in the network. 

To Implant firewall in Azure, we may need to follow these steps:

Lets Assume Azure is a building, you have create a office in the building 

1 AzureFirewallSubnet → The guard’s office.

2 Firewall Instance → The guard itself.

3 Route Table → Road signs inside your house. trafic going out should go through rought table. this can be done using UDR.

4 User Defined Route (UDR) → A custom road sign that says “Use the guard.”

5 Associate Subnet to Route → Put the sign in the right room so people follow it.

6 Configure Rules → Tell the guard what to allow/block.

The Firewall works on Network so the firewall setup can be done in virtual network

1 Create Virtual network in a resource or already created network 
Open Virtual Network and click subnet
Add new subnet
Name: AzureFirewallSubnet

2 Search for Firewall in the search box  crete a Firewawll

3 Route table: Search for route table> Create a new route table in the same resource.

4 Open the route table and click route add a new route
Name as per the rule
Address: 0.0.0.0/0 (any address
next hop: virtual adddress
IP address: Private IP of Firewall

Now the firewall route is created, Now need to add this route to one or more subnets.

5 Associate with your subnet: Click subnet in firewall ooute which you have create and click associate subnets.

