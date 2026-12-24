# ansible-apps_vim

[![Galaxy Role](https://img.shields.io/badge/galaxy-apps_vim-purple?style=flat)](https://galaxy.ansible.com/lotusnoir/apps_vim)
[![Version](https://img.shields.io/github/release/lotusnoir/ansible-apps_vim.svg)](https://github.com/lotusnoir/ansible-apps_vim/releases/latest)
[![GitHub repo size](https://img.shields.io/github/repo-size/lotusnoir/ansible-apps_vim?color=orange&style=flat)](https://galaxy.ansible.com/lotusnoir/apps_vim)
[![downloads](https://img.shields.io/ansible/role/d/lotusnoir/apps_vim)](https://galaxy.ansible.com/lotusnoir/apps_vim)
[![License](https://img.shields.io/badge/license-Apache--2.0-brightgreen?style=flat)](https://opensource.org/licenses/Apache-2.0)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

## Description

Installs vim with a system-wide configuration (`/etc/vim/vimrc.local`), and optionally pathogen with a set of plugins cloned from Git.

`/etc/vim/vimrc.local` applies to all users; on RedHat-family systems a block is added to `/etc/vimrc` to load it. With `vim_pathogen_install`, the role installs pathogen, airline and fugitive from the Debian packages, or from Git on RedHat-family systems, and loads every plugin found in `vim_pathogen_dir/bundle` and `~/.vim/bundle`.

## Requirements

none

## Supported platforms

| OS | Versions |
|----|----------|
| Ubuntu | jammy, noble, resolute |
| Debian | bullseye, bookworm, trixie |
| Rocky | 8, 9, 10 |
| OracleLinux | 8, 9, 10 |
| RedHat | 8, 9, 10 |

## Benchmark

Mean time spent in the role during its CI tests, in a container. The second run has nothing to change.

| Distribution | First run | Second run | Tests |
|--------------|----------:|-----------:|------:|
| debian11 | 313.4 s | 107.5 s | 1 |
| debian12 | 203.2 s | 109.8 s | 1 |
| debian13 | 238.8 s | 119.8 s | 1 |
| oraclelinux10 | 80.7 s | 34.1 s | 1 |
| oraclelinux8 | 85.0 s | 38.3 s | 1 |
| oraclelinux9 | 81.1 s | 32.1 s | 1 |
| redhat10 | 80.1 s | 38.9 s | 1 |
| redhat8 | 73.5 s | 30.6 s | 1 |
| redhat9 | 69.0 s | 35.1 s | 1 |
| rocky10 | 111.1 s | 38.4 s | 1 |
| rocky8 | 110.4 s | 36.8 s | 1 |
| rocky9 | 217.7 s | 117.4 s | 1 |
| ubuntu22 | 127.9 s | 44.5 s | 1 |
| ubuntu24 | 87.8 s | 41.0 s | 1 |
| ubuntu26 | 305.2 s | 65.4 s | 1 |
| **Mean** | **145.7 s** | **59.3 s** | 15 |

## Role variables

See [variables](/defaults/main.yml) for the full list with raw defaults.

### Source of the files

| Variable | Default | Description |
|----------|---------|--------------|
| `vim_pathogen_plugins_base_url` | official URL | Git server of the plugins, or a mirror with the same paths. |
| `vim_pathogen_url` | official URL | RedHat family: pathogen.vim. |
| `vim_pathogen_install_origin` | `internet` | `internet`: download, `local`: copy the file from the controller. |
| `vim_pathogen_plugins_local_files` | see defaults | Folder of the controller with one GitHub archive per plugin (`<name>.tar.gz`) and `pathogen.vim`, used when `vim_pathogen_install_origin` is `local`. |

### Install

| Variable | Default | Description |
|----------|---------|--------------|
| `vim_pathogen_install` | `false` | Install and configure pathogen and airline. Required for all plugins below. |
| `vim_pathogen_dir` | `/usr/share/vim/addons` | Directory containing the `bundle` directory of the plugins. |
| `vim_default_pathogen_plugins_install` | `false` | Install the default plugins: solarized, nerdtree, gitgutter, floaterm, jinja2, toml, mikrotik and ansible; plus powerline, airline, airline themes, fugitive and devicons on RedHat-family systems. |
| `vim_custom_pathogen_plugins` | `[]` | Other plugins: list of `name`, `url`, `enabled` and optionally `config_file` (template rendered to `/etc/vim/<name>.vim`). |

### Config

| Variable | Default | Description |
|----------|---------|--------------|
| `vim_color` | `elflord` | Color scheme. Applied last, it replaces the one of the solarized plugin. |
| `vim_airline_theme` | `luna` | Theme of airline. |

Internal variables (`vars/debian.yml`, `vars/redhat.yml`): packages, list of default plugins, commit and checksum of pathogen on RedHat-family systems.

### Notes

> Plugins are not pinned: each run updates them to the last commit of their repository.
>
> Setting a variable back to false, or removing a plugin from the list, does not uninstall it.
>
> On RedHat-family systems, airline is only installed with `vim_default_pathogen_plugins_install`.
>

## Generated files layout

```text
/etc/vim/vimrc.local
/etc/vimrc                               (RedHat family, block loading vimrc.local)
/etc/vim/pathogen.vim, /etc/vim/airline.vim             (vim_pathogen_install)
/etc/vim/<plugin>.vim                    (configuration of each plugin)
{{ vim_pathogen_dir }}/bundle/<plugin>   (Git clones)
/usr/share/vim/vimfiles/autoload/pathogen.vim           (RedHat family, vim_pathogen_install)

```

## Tags

| Tag | Scope |
|-----|-------|
| `always` | Entire role — no granular tags defined in this role. |

## Examples

Install vim and its configuration, without plugin.

```yaml
---
- hosts: apps_vim
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_vim # or lotusnoir.base.apps_vim
```

Install the default plugins with other colors.

```yaml
---
- hosts: apps_vim
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_vim # or lotusnoir.base.apps_vim
  vars:
    vim_pathogen_install: true
    vim_default_pathogen_plugins_install: true
    vim_color: "desert"
    vim_airline_theme: "powerlineish"
```

Install a single plugin with its configuration.

```yaml
---
- hosts: apps_vim
  become: true
  become_method: sudo
  gather_facts: true
  roles:
    - role: ansible-apps_vim # or lotusnoir.base.apps_vim
  vars:
    vim_pathogen_install: true
    vim_custom_pathogen_plugins:
      - name: "my-plugin"
        url: "https://git.example.org/tools/my-plugin.git"
        enabled: true
        config_file: "my-plugin.vim.j2"
```

## License

This project is licensed under Apache License. See [LICENSE](/LICENSE) for more details.

## Author Information

- [Philippe LEAL](https://github.com/lotusnoir)
