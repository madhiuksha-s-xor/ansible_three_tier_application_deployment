Three-Tier Task Management Application Using Ansible and AWS
1. Project Overview
This project demonstrates how to deploy a three-tier web application on AWS EC2 instances using Ansible automation.
The application is a simple Task Management System where users can:
Add new tasks.
View all tasks.
Mark tasks as completed.
Delete tasks.
Ansible automates the installation, configuration, and deployment of the application across three separate servers.
2. Architecture
The project follows a three-tier architecture:
Web Tier: Nginx acts as a reverse proxy and receives HTTP requests from users.
Application Tier: A Python Flask application processes requests and communicates with the database.
Database Tier: PostgreSQL stores task information.
Architecture Flow
             User / Browser
                    |
                    v
          Web Server (AWS EC2)
                 Nginx
                    |
                    v
       Application Server (AWS EC2)
                Flask
                    |
                    v
        Database Server (AWS EC2)
              PostgreSQL
Ansible runs from a control node and manages all three EC2 instances through SSH.
3. Technologies Used
TechnologyPurposeAWS EC2Hosting the three serversAnsibleConfiguration management and deployment automationLinuxServer operating systemNginxWeb server and reverse proxyPythonApplication programming languageFlaskBackend web frameworkPostgreSQLRelational databaseAnsible VaultProtecting database credentialssystemdManaging the Flask application serviceGitVersion control
4. Application Features
Add tasks through a web interface.
Display tasks stored in PostgreSQL.
Mark tasks as completed.
Delete tasks.
Health-check endpoint.
Database connectivity test.
Automated deployment using Ansible roles and playbooks.
5. Project Structure
three-tier-ansible/
│
├── ansible.cfg
│
├── inventory/
│   ├── hosts.ini.example
│   ├── group_vars/
│   │   ├── appservers.example.yml
│   │   └── dbservers.example.yml
│   └── host_vars/
│       └── web-server.example.yml
│
├── playbooks/
│   └── site.yml
│
└── roles/
    ├── web/
    │   ├── tasks/
    │   ├── handlers/
    │   ├── templates/
    │   ├── defaults/
    │   └── vars/
    │
    ├── app/
    │   ├── tasks/
    │   ├── handlers/
    │   ├── templates/
    │   ├── defaults/
    │   └── vars/
    │
    └── db/
        ├── tasks/
        ├── handlers/
        ├── defaults/
        └── vars/
Note: The example inventory and variable filenames above are templates for the repository. Create the corresponding local configuration files before deployment.
6. Infrastructure Setup
Create three AWS EC2 instances:
Web Server
Application Server
Database Server
Configure security groups to allow only the required traffic.
ServerPortPurposeWeb Server22SSH accessWeb Server80HTTP trafficApplication Server22SSH accessApplication Server5000Flask traffic from Web ServerDatabase Server22SSH accessDatabase Server5432PostgreSQL traffic from Application Server
Restrict SSH access to trusted IP addresses. Allow application and database traffic only from the appropriate server or security group.
7. Prerequisites
Before deployment, make sure you have:
Three AWS EC2 instances.
SSH access to all three instances.
Ansible installed on the control node.
Python 3 installed on the managed servers.
Git installed.
AWS security groups configured.
Ansible Vault available.
Install Ansible on an Ubuntu control node:
sudo apt update
sudo apt install ansible -y
Install the PostgreSQL Ansible collection:
ansible-galaxy collection install community.postgresql
8. Configuration
Step 1: Configure the Inventory
Copy the example inventory:
cp inventory/hosts.ini.example inventory/hosts.ini
Replace the placeholder IP addresses with your own EC2 public IP addresses.
Step 2: Configure Variables
Create the required local group and host variable files using the example templates.
Update the values according to your infrastructure:
Application port
Application directory
Database private IP
Database name
Database username
Web server backend configuration
Use private IP addresses for communication between EC2 instances wherever possible.
Step 3: Configure Ansible Vault
The database password is protected using Ansible Vault.
Create the encrypted Vault file:
ansible-vault create inventory/group_vars/dbservers_vault.yml
Add the database password variable:
vault_db_password: "YOUR_DATABASE_PASSWORD"
Save and close the file.
Ansible Vault encrypts the file so the password is not stored as plain text.
9. Deployment
Run the Ansible playbook from the project root:
ansible-playbook -i inventory/hosts.ini playbooks/site.yml --ask-vault-pass
The playbook configures the three servers:
Installs and configures Nginx on the Web Server.
Installs Python dependencies and deploys the Flask application on the Application Server.
Installs and configures PostgreSQL on the Database Server.
Creates the database, database user, and tasks table.
Configures the Flask application as a systemd service.
Connects the application to PostgreSQL.
10. Application Access
After successful deployment, open the Web Server public IP in your browser:
http://YOUR_WEB_SERVER_PUBLIC_IP
The Task Management Application should be displayed.
11. API Endpoints
MethodEndpointDescriptionGET/Displays the applicationGET/healthChecks application healthGET/db-testTests database connectivityPOST/tasksCreates a taskGET/tasksRetrieves all tasksPUT/tasks/<task_id>/completeMarks a task as completedDELETE/tasks/<task_id>Deletes a task
Example: Create a Task
curl -X POST http://YOUR_WEB_SERVER_PUBLIC_IP/tasks \
-H "Content-Type: application/json" \
-d '{"title":"Learn Ansible"}'
Example: View Tasks
curl http://YOUR_WEB_SERVER_PUBLIC_IP/tasks
12. Ansible Automation
This project uses Ansible roles to organize automation.
Web Role: Installs Nginx and configures reverse proxy settings.
Application Role: Deploys the Flask application, templates, environment configuration, and systemd service.
Database Role: Installs PostgreSQL, creates the database and user, and configures the tasks table.
The main playbook is responsible for executing the roles on their respective server groups.
13. Security Considerations
Database credentials are protected using Ansible Vault.
Database communication uses the private network.
Application access is restricted through AWS security groups.
SSH access should be restricted to trusted sources.
Secret files, private keys, and real infrastructure configuration should not be committed to GitHub.
The Flask development server is used for this learning project. A production deployment should use a production WSGI server such as Gunicorn.
14. Learning Outcomes
Through this project, I practised:
Understanding three-tier architecture.
Managing AWS EC2 instances.
Configuring SSH connectivity.
Writing Ansible inventories and playbooks.
Organizing automation using Ansible roles.
Using Ansible variables and templates.
Protecting credentials using Ansible Vault.
Deploying a Python Flask application.
Configuring Nginx as a reverse proxy.
Managing PostgreSQL databases.
Managing Linux services using systemd.
Testing application and database connectivity.
15. Future Improvements
Deploy Flask using Gunicorn.
Add HTTPS using SSL/TLS.
Add monitoring and logging.
Implement CI/CD using GitHub Actions.
Add automated application tests.
Use Ansible tags for selective deployment.
Project: Three-Tier Task Management Application
Automation: Ansible
Infrastructure: AWS EC2
Application: Python Flask
Database: PostgreSQL
 
 
