# Ansible Configuration Management

This project automates the configuration of a Linux server using Ansible roles.

## Roles included:
- **base**: Updates OS, installs essential tools (Docker, fail2ban, etc.), and configures UFW.
- **ssh**: Sets up SSH keys and disables password authentication for security.
- **nginx**: Installs and starts the Nginx web server.
- **app**: Deploys a static website directly from a GitHub repository.

## Requirements:
- Ansible installed on your local machine.
- A Linux server (Ubuntu/Debian) with SSH access.

## Usage:
1. Update `inventory.ini` with your server's IP.
2. Run the full playbook:
   ```bash
   ansible-playbook -i inventory.ini setup.yml
   ```
3. Run a specific role using tags:
   ```bash
   ansible-playbook -i inventory.ini setup.yml --tags "nginx"
   ```


Project url: https://roadmap.sh/projects/configuration-management
