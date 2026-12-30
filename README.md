# KPRIT College Website Deployment using Ansible

## Project Description
This project demonstrates how to deploy a KPRIT college website using Ansible automation on an Amazon Linux EC2 instance.

## Project Objectives
- Install Apache web server using Ansible.
- Start and enable Apache service.
- Deploy the college website.
- Display KPRIT college departments.
- Provide a link to Docker architecture image.

## Technologies Used
- AWS EC2
- Amazon Linux
- Ansible
- Apache HTTP Server
- HTML
- Git and GitHub
- Visual Studio Code

## Project Structure

```text
ansible-codes-kprit/
├── deploy.yml
├── index.html
├── docker.png
└── README.md
```

## College Departments
1. Computer Science
2. Electronics
3. Electricals
4. Mechanical
5. Civil

## Deployment Steps

1. Clone the GitHub repository.
2. Configure the Amazon Linux EC2 instance.
3. Install Ansible on the control node.
4. Configure the Ansible inventory.
5. Execute the playbook.

```bash
ansible-playbook -i inventory deploy.yml
```

## Website Access

Open the EC2 public IP address in your browser:

```text
http://YOUR-EC2-PUBLIC-IP
```

## Expected Output

The webpage displays:
- My College Name is KPRIT
- Designed by Pravalika
- List of college departments
- Docker architecture image link

## Author
Pravalika

## Project Status
In Progress