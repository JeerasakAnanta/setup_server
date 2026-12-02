# setup_server

Two Bash scripts for setting up and doing a basic security check of an Ubuntu server.

## Scripts

### `setup_ubuntu_server.sh`

- Updates and upgrades system packages
- Installs `curl`, `wget`, `git`, `vim`, `ufw`, `net-tools`, `build-essential`, `software-properties-common`
- Prompts for a hostname and sets it with `hostnamectl`
- Allows OpenSSH and enables the UFW firewall
- Installs, enables and starts `fail2ban`
- Contains commented-out optional steps for installing Nginx and Docker (`docker.io`)

### `check_vulnerabilities.sh`

- Reports the number of outdated (upgradable) packages
- Installs (if missing) and runs a [Lynis](https://cisofy.com/lynis/) system audit
- Checks whether UFW is active
- Lists services listening on the network using `ss`

## Requirements

- Ubuntu (or another Debian-based system using `apt`)
- A user with `sudo` privileges

## Usage

```bash
git clone https://github.com/JeerasakAnanta/setup_server.git
cd setup_server
chmod +x setup_ubuntu_server.sh check_vulnerabilities.sh

./setup_ubuntu_server.sh
./check_vulnerabilities.sh
```

Warning: the setup script enables the firewall with only OpenSSH allowed. If you use a non-default SSH port or need other services reachable, adjust the `ufw` rules first to avoid locking yourself out. Review the scripts before running them on a production machine.
