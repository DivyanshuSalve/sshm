# SSHM - SSH Manager for macOS

A comprehensive SSH management tool with aliases, key management, and interactive help.

![Version](https://img.shields.io/badge/version-1.0.0-blue)
![Platform](https://img.shields.io/badge/platform-macOS-lightgrey)
![License](https://img.shields.io/badge/license-MIT-green)

## Features

- **Host Aliases**: Save SSH connection details and connect using simple aliases
- **Key Management**: Organize SSH keys with names and multiple aliases
- **Key Regeneration**: Replace keys while preserving aliases and names
- **SCP Shortcuts**: Use aliases for file transfers
- **Interactive Help**: Built-in hierarchical help menu
- **Unique Constraints**: Prevents duplicate names/aliases across keys and hosts

## Installation

### 1. Install Dependencies

```bash
brew install jq
```

### 2. Install SSHM

```bash
# Download the script
curl -O https://raw.githubusercontent.com/YOUR_USERNAME/sshm/main/sshm

# Make executable
chmod +x sshm

# Move to PATH
sudo mv sshm /usr/local/bin/

# Verify installation
sshm --version
```

## Quick Start

```bash
# Add an existing SSH key
sshm key add mykey ~/.ssh/id_ed25519

# Add a host
sshm host add myserver root@192.168.1.100 22 mykey

# Connect!
sshm connect myserver

# Connect with port forwarding
sshm connect myserver -L 8080:localhost:8080

# Copy files
sshm scp myserver:/path/to/files/* ~/Downloads/
```

## Commands

### Key Management

| Command | Description |
|---------|-------------|
| `sshm key add <name> [path]` | Add existing key or generate new one |
| `sshm key list` | List all registered keys |
| `sshm key show <name>` | Display public key |
| `sshm key remove <name>` | Remove key from SSHM (keeps file) |
| `sshm key regenerate <name>` | Replace key, keep aliases |
| `sshm key alias add <key> <alias>` | Add alias to key |
| `sshm key alias remove <key> <alias>` | Remove alias |
| `sshm key alias list [key]` | List aliases |

### Host Management

| Command | Description |
|---------|-------------|
| `sshm host add <alias> <user@host> [port] [key]` | Add new host |
| `sshm host list` | List all hosts |
| `sshm host edit <alias>` | Interactive host editor |
| `sshm host remove <alias>` | Remove host |
| `sshm host rename <old> <new>` | Rename host alias |

### Connections

| Command | Description |
|---------|-------------|
| `sshm connect <alias> [args]` | SSH to host |
| `sshm scp <src> <dst> [args]` | SCP with aliases |

### Help

| Command | Description |
|---------|-------------|
| `sshm help` | Interactive help menu |
| `sshm version` | Show version |

## Examples

### Setting Up a Cloud Server

```bash
# Add your SSH key
sshm key add cloudkey ~/.ssh/id_cloudserver

# Add the server
sshm host add gpu-server root@192.168.1.100 22 cloudkey

# Connect
sshm connect gpu-server
```

### Port Forwarding

```bash
# Forward local port 8188 to remote 8188 (e.g., for web GUI)
sshm connect gpu-server -L 8188:localhost:8188
```

### File Transfers

```bash
# Download files
sshm scp gpu-server:/workspace/output/*.png ~/Downloads/

# Upload files
sshm scp ~/local/file.txt gpu-server:/remote/path/
```

### Key with Multiple Aliases

```bash
# Add a key
sshm key add main ~/.ssh/id_ed25519

# Add aliases (all point to same key)
sshm key alias add main personal
sshm key alias add main default
sshm key alias add main work

# Now 'main', 'personal', 'default', 'work' all work
```

### Regenerate Key (Security Update)

```bash
# Old key is backed up, new key generated, aliases preserved
sshm key regenerate mykey

# Don't forget to update the public key on your servers!
```

## Data Storage

SSHM stores configuration in `~/.sshm/`:

- `keys.json` - Key registry with paths and aliases
- `hosts.json` - Host configurations

SSH keys remain in their original locations (typically `~/.ssh/`).

## Requirements

- macOS (tested on macOS 12+)
- Bash 4.0+
- jq (JSON processor)
- OpenSSH

## License

MIT License - feel free to use, modify, and distribute.

## Contributing

Contributions welcome! Please open an issue or submit a PR.

## Troubleshooting

### "command not found: sshm"

```bash
# Check if installed
ls -la /usr/local/bin/sshm

# Verify PATH includes /usr/local/bin
echo $PATH
```

### "jq: command not found"

```bash
brew install jq
```

### "Permission denied" when connecting

```bash
# Fix key permissions
chmod 600 ~/.ssh/your_key
chmod 700 ~/.ssh
```

### Reset SSHM Configuration

```bash
# Remove all SSHM data (keys files remain)
rm -rf ~/.sshm
```
