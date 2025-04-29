## Network Setup
* MGMT01 is assigned a static IP of 172.16.1.14 /24
* Default Gateway of 172.16.1.2
* DNS servers of 172.16.1.12 and 172.16.1.13
* <img src=https://github.com/user-attachments/assets/0e9815cc-f9b9-4804-9809-1e1629f91cd9 width=60%>

## Adding Active Directory




## Configuring DNS Records 

1.) If you have not already created your forward lookup and reverse lookup zones, do so now (right click on the server of choice, and click new zone. The wizard will guide you through the process)

2.) Once done, add your hosts in the forward lookup zone. Assuming your reverse lookup zone is created, it will auto-populate pointer records as well.

<img src=https://github.com/user-attachments/assets/bdbe130b-89e4-4531-960e-7c90b461e33c width=50%>

## Setting up GPO 

1.) In Server Manager select "Add Roles and Features" .
    
2.) Select MGMT01 as your server.

3.) Under server roles, select Group Policy Management under features. Then install it.

4.) Next, open Group Policy Manager and configure your GPOs. Example screenshots of a GPO configured eg. the Wallpaper GPO will be pictured below.

<img src=https://github.com/user-attachments/assets/b83d527b-8872-41b7-81e8-7b8c99a1e3cf width=50%>

## DFS Share

1.) In Server Manager select "Add Roles and Features" .
    
2.) Select DFS1 as your server.

3.) Under server roles, select DFS Replication and DFS Namespaces under File and Storage Services and File and iSCSI Services. Also make sure to install DFS Management Tools.

4.) Next Open DFS Manager and select "Create a Namespace" type in mgmt01 and select next.

5.) In the edit settings page
1. Type "mgmt01" into the namespace server.
1. Select "dfs01" as the shared folder
1. MAKE SURE TO SELECT "All users have read and write permissions"

6.) Make sure that the namespace type is set to "Domain-Based" and make sure you also note down the path.

7.) In DFS Managment you will find a folder called `\fftj.local\dfs01` Right click on New Folder and name it "Test-Share" Then link the two dfs computers. 

8.) Go to Replicate Folder Wizard. In the replication group it shoudl say something like `fftj.local\dfs01\Test-Share` Then from here you can select you primary controller which is dfs01. *MAKE SURE YOU SELECT FULL MESH*

9.) There will be a tab that says "Confirmation" and if everything is correct then you will see "Success" 

10.) Now you can navigate to fftj.local\dfs01\Test-Share and files will be able to be shared & replicated. 