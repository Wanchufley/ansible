# UFW Configuration Role for Ansible

This Ansible role configures UFW with basic security rules:
- Allows SSH if `allow_ssh: true`
- Allows all outgoing traffic
- Blocks all incoming traffic by default
- Allows internal LAN access (`local_subnet`)
- Allows all Tailscale traffic (`100.64.0.0/10`)
- Enables UFW

## Variables
Customize in `vars/main.yml`:
- `ssh_port`: SSH port (default: 22)
- `allow_ssh`: Whether to allow SSH (default: true)
- `local_subnet`: Your LAN subnet (default: "192.168.1.0/24")

## Usage
Apply the role in your Ansible playbook:

```yaml
- hosts: all
  become: true
  roles:
    - ufw-config
```

---

## How to Use This Role
1. Save this structure inside your **Ansible roles directory** (`roles/ufw-config/`).
2. Add the role to your **playbook** (`ufw-setup.yaml` or equivalent):

```yaml
- hosts: all
  become: true
  roles:
    - ufw-config
```

3. Run the playbook:

```bash
ansible-playbook -i inventory ufw-setup.yaml
```

UFW will now be properly configured across all your VMs, LXCs, and containers!