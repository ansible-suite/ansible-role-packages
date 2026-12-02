# packages

1. [Overview](#overview)
1. [Example `requirements.yml` for Ansible site](#example-requirementsyml-for-ansible-site)
1. [Example playbook](#example-playbook)
1. [Default variables](#default-variables)
1. [Development](#development)
1. [License](#license)

# Role: ansible-suite.packages

## Overview

This role installs and removes system packages. It uses
`ansible.builtin.package`, so the choice of the package manager is left to the
target operating system.

Packages listed in `packages` are installed and packages listed in
`packages_remove` are removed. Both lists are empty by default. They may contain
nested lists, which the role flattens with the `flatten` filter.

Installation runs before removal, so a package present in both lists ends up
removed.

## Example `requirements.yml` for Ansible site

```yaml
---
roles:
  - name: ansible-suite.packages
    src: git+https://github.com/ansible-suite/ansible-role-packages.git
```

## Example playbook

```yaml
---
- name: Manage system packages
  hosts: all
  become: true
  roles:
    - role: ansible-suite.packages
      vars:
        packages:
          - curl
          - vim
        packages_remove:
          - telnet
```


## Default variables

#### packages
**List**. Packages to install. May contain nested lists.

``` yml
packages: []
```

#### packages_remove
**List**. Packages to remove. May contain nested lists.

``` yml
packages_remove: []
```


## Development

README.md is **not generated manually**. It is assembled from `docs/*.md` and
comments in `defaults/main.yml` (and `vars/*.yml`):

```bash
make        # help
make doc    # regenerate README.md
make lint   # ansible-lint + yamllint
```

The following rules apply to `defaults/main.yml` and `vars/`:
- Code comments must be in English.
- Give every variable its own block, the easiest approach is to copy
  an existing variable block.
- Write documentation in the comment above the variable. Manually maintained
  sections of the README are in `docs/` (`00`–`02`, `70`–`80`).

## License

[MIT](LICENSE)

