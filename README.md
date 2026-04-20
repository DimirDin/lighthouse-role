# Lighthouse Role

Ansible role for installing and configuring Lighthouse — web UI for ClickHouse.

## Requirements

- Ansible 2.9+
- RHEL/CentOS 7/8
- Nginx (will be installed by role)

## Role Variables

### Defaults (can be overridden)

| Variable | Default | Description |
|----------|---------|-------------|
| `lighthouse_version` | `v23.3.2` | Lighthouse version (git tag) |
| `lighthouse_install_dir` | `/opt/lighthouse` | Installation directory |
| `lighthouse_port` | `8080` | Nginx listening port |
| `lighthouse_user` | `lighthouse` | System user |
| `lighthouse_group` | `lighthouse` | System group |

### Variables (should not be overridden)

| Variable | Description |
|----------|-------------|
| `lighthouse_service_name` | Service name |
| `lighthouse_repo_url` | Git repository URL |
| `lighthouse_config_file` | Path to config file |

## Dependencies

None.

## Example Playbook

```yaml
- hosts: lighthouse
  roles:
    - role: lighthouse-role
      vars:
        lighthouse_port: 8080
License

MIT
