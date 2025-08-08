install_docker_and_dcompose
This Ansible role installs Docker and Docker Compose v2, configures the Docker daemon, adds users to the appropriate groups, and verifies the installation.
✅ Requirements

    Debian/Ubuntu-based system with apt package manager

    SSH access to target hosts (port 22 must be open)

    Sudo/root privileges on target machines

    Internet access to download Docker Compose

    No external Python dependencies required (e.g., boto, etc.)

⚙️ Role Variables

You can customize this role using the following variables:
| Variable                                  | Description                                 | Type                       | Example          | Required                        |
| ----------------------------------------- | ------------------------------------------- | -------------------------- | ---------------- | ------------------------------- |
| `install_docker_and_dcompose_user_groups` | List of groups to add the new Linux user to | `string` (comma-separated) | `"admin,docker"` | ❌ *(default: `"admin,docker"`)* |

🔧 Tasks Performed

    Waits for SSH port (22) to be open and reachable

    Installs Docker using apt

    Adds the admin user to the docker group

    Resets the connection to apply group changes

    Starts the Docker service using systemd

    Checks Docker daemon status

    Creates the directory for Docker CLI plugins

    Downloads Docker Compose v2 binary

    Verifies Docker Compose version

    Creates a new Linux user fabien and adds them to specified groups

📦 Dependencies

None. This role does not depend on any other roles from Ansible Galaxy.
🚀 Example Playbook

- name: Install and configure Docker and Docker Compose
  hosts: all
  become: true
  vars:
    install_docker_and_dcompose_user_groups: "admin,docker"
  roles:
    - role: install_docker_and_dcompose

🪪 License

BSD
👤 Author Information

Fabien Hasiaina Andrianambinintsoa
DevOps Engineer passionate about automation, infrastructure as code, and cloud technologies.

🔗 LinkedIn Profile
Linkedin : https://www.linkedin.com/in/fabien-andrianambinintsoa