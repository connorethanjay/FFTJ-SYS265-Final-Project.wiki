## Network Setup




## Adding Active Directory




## Configuring DNS Records 


## Setting up GPO 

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