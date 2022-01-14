What is Ansible?
Ansible delivers simple IT automation that ends repetitive tasks and frees up DevOps teams for more strategic work
It automates configuration management, cloud provisioning, application deployment, intra-service orchestration, and many other IT needs.
How Ansible Works?
Ansible does not use any agent. Yes, you heard it right! Ansible also does not use any additional custom security infrastructure, which makes it very flexible and it can run on anything. It manages entities/servers via SSH (Secure Shell)
Ansible works by connecting to our nodes/servers and pushing out small programs via ssh, called "Ansible Modules"
Ansible Concepts
Control Node
Managed Nodes
Collections
Inventory
Tasks
Modules
Playbooks

                                              **# ## #  Ansible LAB Setup**
**Pre-requisite: **
1.	Amazon Web Services Account
2.	Install MobaXterm for server Login – Optional. You can use Putty also. 
3.	3 EC2 Instances- Amazon Linux (Control Node) RHEL (Managed Node1) Amazon Linux (Managed Node 2)
4.	For Security Group – Inbound rules- Open 22 port, HTTP

**Execute below steps on control node and Managed nodes. (Steps # 1 to 5)**
1] Login to servers and sudo to root user
              Sudo su –
2] Update the hostname: sudo hostname Ansible-controlNode or update the vim /etc/hostname file - Optional
3] Create a user and set a password: useradd ansadmin    passwd ansadmin
4] Grant sudo access to ansadmin user: Add ansadmin to sudoers file
      visudo 
 
5] Enable Password based authentication
     vim /etc/ssh/sshd_config
PasswordAuthentication yes   (It should be uncommented)
Restart sshd server: service sshd restart or service sshd reload
# To disable tunneled clear text passwords, change to no here!
PasswordAuthentication yes
#PermitEmptyPasswords no
#PasswordAuthentication no
Steps to perform on Ansible-ControlNode
1.	Generate new ssh keys
Sudo su – ansadmin   (Switch to ansadmin)
Ssh-keygen
Cd .ssh
Ls –ltr   
              
              
ssh-copy-id 172.31.14.3      --- copy public key on target server(Managed Nodes), always use private IP address.vim
Use : ip addr      to get the ip address.
ssh 172.31.14.3  ---Check the ssh connection
2.	Install python latest version
yum install python     --If its already installed then ignore this step
yum install python-pip
3.	Ansible installation using pip 
pip install Ansible
	If installing Ansible from package manager, the latest Ansible.cfg file should be present in /etc/Ansible. If you installed Ansible from pip or from source, you may want to create this file in order to override default settings in Ansible
4.	Create a Ansible folder : mkdir /etc/Ansible
5.	Create a Ansible.cfg file under /etc/Ansible 
6.	Copy default Ansible.cfg from below location 
https://github.com/ansible/ansible/blob/stable-2.9/examples/ansible.cfg
7.	Create a hosts file : touch hosts
8.	Add RHEL server IP private IP address into hosts file.
Or you can use below command to install Ansible directly on Amazon Linux EC2
sudo amazon-linux-extras install ansible2
Setup Completed
