# SYS265 Final Project - fftj.local

## Topology

<img src=https://github.com/user-attachments/assets/023be61c-9709-4fd6-9b50-419fe028bf2a width=90%>

## Hosts

| Hosts  | Purpose |
| ------------- | ------------- |
| [[DC01]] | Primary Domain Controller  |
| [[DC02]] | Secondary Domain Controller  |
| [[DHCP01]] | Primary DHCP Server |
| [[DHCP02]] | Secondary DHCP Server  |
| [[DFS01]] | Primary Distributed File Server |
| [[DFS01]] | Secondary Distributed File Server  |
| [[MGMT01]] | Active Directory / Windows MGMT Server|
| [[MGMT02]] | Ansible Controller VM |
| [[Docker01]] | Docker Server - Heimdall Deployment|
| [[Util]] | Application Provisioning VM |
| [[WKS01]] | Workstation VM #1 |
| [[WKS02]] | Workstation VM #2 |


***
# ✅ Project Tasks

[RVTM Table](https://github.com/connorethanjay/FFTJ-SYS265-Final-Project/blob/main/RVTM.md) (Videos)

[Issues](https://github.com/connorethanjay/FFTJ-SYS265-Final-Project/wiki/Issues)

### Milestone 1
| Task | Description |
|------|-------------|
| [x] Routing Works| Systems can talk to one another and route to the internet |
| [x] Domain Users are created| Domain Users all work and have correct permissions |
| [x] Domain Joined| WKS1 and WKS2 both domain joined |
| [x] Redundant ADDS| this means that either can be down and that domain services are still provided |
| [x] Documentation Updated | Github is updated and tasks are updated |



### Milestone 2
| Task | Description |
|------|-------------|
| [x] Redundant Linux DHCP works| Linux DHCP is verified and working |
| [x] Ansible Controller and nodes are configured| Verify that Ansible is working with windows computers |
| [x] Util is domain joined| Join to the fftj.local |
| [x] MGMT02 configured | Github updated with documentation and MGMT02 is working |
| [x] Documentation Updated | Github is updated and tasks are updated |




### Milestone 3
| Task | Description |
|------|-------------|
| [x] Docker service is deployed| Heimdall is able to be deployed |
| [X] DFS based profiles| DFS (Distributed File System) can be used to logically group file shares across multiple servers |
| [x] Ansible Services| Ansible Services working and verified |
| [x] Ansible Users| Ansible has correct users and permissions|
| [ ] Group Policy completed | Group Policy uploaded to github and users have correct permissions |
| [ ] Final Documentation Complete| Github is updated and tasks are updated |


[Final Video](https://drive.google.com/file/d/1mNnIQrgWMuFU9gTkuLq_cDojjk9rtYwY/view?usp=sharing)




