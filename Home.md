Welcome to the cloudlearning wiki!

4/17/2018
Cloud Learning Journey Class #15 Day 1

user12@kiddcorp.com
SBUX1234!
portal.azure.com

Subscription Admin. tied to Sbux enterprise
	- Can view in Cost Management + Billing
	- Limited to 20 cores per region per subscription
ARM - Azure Resource Manager
	- Can use for building deployments
	- Security
	- View Cost
	- Create a resource group for app services and separate for data so you can tear down resources for app services but keep the data
Azure Portal (Always try refreshing)
	- "Blades" - windows that open up to the right
	- Anything asked to be named in Azure can be shared like an object

table4mkvm	
ops@52.237.18.67

Assignment:
australiaeast
Build 2 LBs w/2 vms each and a TM (traffic manager) to route traffic to each of them

1. Create a new resource group, table4mkae
2. Create 1 network security group and share it across multiple vms (If you create a nsg alone, ports will be blocked).
	- name:  table4mknsg
	- use existing resource group:  table4mkae
3. Create availability set
	- name:  table4mkas
	- Fault domains (different rack than previous)
	- Update domains (Put machines in separate update domains to avoid same mw)
4. Create vms:
	- name:  table4mkvm1, table12mkvm2
	- Availability set:  table4mkas
	- Network Security group:  table4mknsg
	- Set Auto Shut Down
	- Leave all else on default (to create its own)
5. Connect 
	- git-bash (not working)
	- Or from the serial console (preview), ssh to 10.0.0.5 login with ops (Starbucks1234!)
6. Install web services:  sudo apt-get install nginx -y on both vms
	- Run curl localhost command to verify on both vms
7. Create http landing pad 
	- sudo nano /var/www/html/index.html
	- Enter "region name" "vm num"
	- Save
	- Default file type
8. Create inbound security rules for port 80 and port 22
9. Create load balancer
	- name:  table4mklb
	- add a vm to the backend pool
		- Choose Availability set to ensure the vms are from the same rack
	- health probe - we want all sessions to be rest (stateless). It will be difficult to scale.
		- name:  table4mkhealthprobe
	- load balancer rules	
		- sticky sessions - route user back to the same session opened on (avoid this)
10. Create a traffic manager (points to host name not ip address)
	- Must use search field and search for public ip addreess
	- Every region knows about the TM using a shared meta data. If a resource manager goes down, the TM will still stay up
	
	
	
	
	




