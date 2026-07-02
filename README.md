# Ansible Role: static-sites

[![CI](https://github.com/tjg-homelab/ansible-role-static-sites/actions/workflows/ci.yml/badge.svg)](https://github.com/tjg-homelab/ansible-role-static-sites/actions/workflows/ci.yml)

Deploys static website content into web server document roots on Debian and
RedHat family systems.

**Scope:** this role manages *content only* — it creates each site's docroot
directory and syncs files into it. It does **not** install or configure a web
server, virtual hosts, `ServerName`, TLS, or ports. Pair it with your web
server role (Apache, nginx, etc.), which owns the vhost that points at the
docroot. The two are coupled only by an agreed docroot path.

## Requirements

- A target host with a web server user/group (e.g. `www-data`) already present
- Your site content on the controller, one directory per site (see below)

## Role Variables

| Variable | Default | Description |
|---|---|---|
| `static_sites` | `[]` | List of sites to deploy (see structure below) |
| `static_sites_owner` | `www-data` | Default owner for docroots and files |
| `static_sites_group` | `www-data` | Default group |
| `static_sites_dir_mode` | `"0755"` | Directory mode |
| `static_sites_file_mode` | `"0644"` | File mode |

### `static_sites` item structure

| Key | Required | Description |
|---|---|---|
| `name` | yes | Subdirectory under your `files/` directory holding the site content (copy source) |
| `docroot` | yes | Absolute destination path on the managed host |
| `owner` | no | Per-site owner override |
| `group` | no | Per-site group override |

## Providing site content

The role copies from `files/<name>/` relative to the play (or a role that
depends on this one). Lay your content out like:

```
files/
  example.com/
    index.html
    css/site.css
  blog.example.com/
    index.html
```

```yaml
- hosts: web
  roles:
    - role: static-sites
      vars:
        static_sites:
          - name: example.com
            docroot: /var/www/html/example.com
          - name: blog.example.com
            docroot: /var/www/html/blog.example.com
```

Installing via `requirements.yml`:

```yaml
roles:
  - name: static-sites
    src: https://github.com/tjg-homelab/ansible-role-static-sites.git
    version: v1.0.0
```

## Testing

Molecule (Docker driver) deploys a bundled fixture site, checks idempotence,
and verifies docroot creation, file deployment, ownership/modes, and directory
recursion against Debian 12, Debian 13, and Ubuntu 24.04.

```bash
pip install ansible-core molecule molecule-plugins[docker] docker
ansible-galaxy collection install community.docker ansible.posix
molecule test
```

## License

MIT

## Author

Rodney Nissen ([The Jira Guy](https://thejiraguy.com))
