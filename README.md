README.md
markdown

# Simple Apache Role

Installs and starts Apache web server on RHEL/CentOS or Debian/Ubuntu systems.

## Requirements

- Ansible 2.9+
- Supported OS: CentOS 7/8, Ubuntu 18.04/20.04

## Variables

```yaml
# Package name (auto-detected by default)
apache_package_name: "httpd" or "apache2"

# Service name (auto-detected by default)
apache_service_name: "httpd" or "apache2"

Example Playbook
yaml

- hosts: webservers
  roles:
    - peterukpabi.apache_simple

License

MIT
Author

Peter Uchenna Ukpabi
text