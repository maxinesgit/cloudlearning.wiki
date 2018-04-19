Welcome to the cloudlearning wiki!

## 4/17/2018
## Cloud Learning Journey Class #15 Day 1

user12@kiddcorp.com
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
	
## 4/18/2018
## Cloud Learning Journey Class #15 Day 2

Build a PaAS application (Data and application are owners' responsibility)
Features and how to deploy

1. Fork code from git
2. Create web app
	- App Service Plan/Location - Create a new one (Default is where subscription is centrally based)
		- Create a name for app service plan
		- Choose high number of small (don't buy what you might not use) - Choose Standard 1 for lab
	- Find your webapp in resources (https://table4mkwebapp.azurewebsites.net/)
		- A URL is created, select that to launch the application
		
Deployments 
- Use slots (content of your app and configuration management0
1. Create slot
	- Name: "stage"
	- Configuration Source:  Leave default "Don't clone..."
	- A stage URL link will appear, https://table4mkwebapp-stage.azurewebsites.net/ (Notice the "stage" name)
	Now you have 2 instances to deploy to:  prod and stage
		- prod https://table4mkwebapp.azurewebsites.net/
		- stage https://table4mkwebapp-stage.azurewebsites.net/ 

Deploy from Git to stage
2. Deploy Options
	- Allow access to git 

To make a change:
	- Update html in git repo
	- Save, commit
	- Refresh URL and change is made
	- To swap, be in the stage, open and swap.
	- Refresh both URLs to see the difference.  Prod should have the changes.
	- To swap back, you should have a 3rd "pre-prod" slot so you can swap to a rollback target

Application settings:
- Always on - keep app always running or initiated by user
- Scale out - enable autoscale
	- Name it
	- Set max of 10 
	- Add rule to set scaling/elasticity 
		- ie. If CPU is at max 70% for 5 minutes, increase instance by 1
Web jobs: 
- Can be used to monitor for a file in a storage location and can run a process to pick up the file (using any language ie. Java, C#, batch, ps, etc.)
- Can also use Functions to do some of the same work (Can't be longer than 5 minutes)

Automation Script will provide template to create this app and all the configurations
- available on every level up to the resource group
- generate the script, download and committ to Git
- this could eliminate  chef/puppet - can do some post configuration using this

Console
- Allows devs to see what was deployed (via ls)
	- post commit will update the console (.git directory) 

Storage Account
logs written to storage - need to create a container

Push deployment with Java using Git
1. Deployment options
2. Create a folder on local machine c:\azurestuff\
3. In overview, find the Git clone URL - https://mkajsong@table4mkwebapp1.scm.azurewebsites.net:443/table4mkwebapp1.git
4. In git command line, do a git clone https://mkajsong@table4mkwebapp1.scm.azurewebsites.net:443/table4mkwebapp1.git to copy to local directory
4. Now in C:/azurestuff/table4mkwebapp1/ there should be a webapps folder
5. Now deploy
6. Deploy to Azure 

AZ commands:
az account list-locations -o table
az vm image list -o table 
az group create -n table4mkrg -l southeastasia (Verify in portal)
note:  Create key on your local machine:
1. cd c:/azurestuff
2. ssh-keygen
3. Store in ./azure
4. create vm 
	- CD \
	- cd azurestuff
	- az vm create -n table4mkvm -g table4mkrg --image UbuntuLTS --admin-username azureops --ssh-key-value ./azure.pub
ssh -i ./azure azureops@

5. delete
	- az group delete -n table4mkrg -y --no-wait


			
	
	
	




