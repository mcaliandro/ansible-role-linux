Ansible role for Linux hosts
=========

This role provides a generic management of Linux hosts. Here, a list of supported actions:
- setup a hostname;
- installation and removal of packages;
- disable active swaps;
- create and configure swap file;
- setup kernel settings using `sysctl`;
- load and blacklist kernel modules using `modprobe`.


Requirements
------------

The role expects a standard base system with `coreutils`, `util-linux`, `kmod` and `procps` (`procps-ng` on RedHat), present on every supported release.
When `linux_sshd_config` or `linux_sshd_config_dropin_files` is set, `openssh-server` must be installed: add it to `linux_packages` if needed, since packages are installed before the sshd tasks.

See `requirements.yml`.

From collection [ansible.posix](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/index.html), version 2.2.2:
- [mount](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/mount_module.html) module to add the swap file to `fstab`.

From collection [community.general](https://docs.ansible.com/projects/ansible/latest/collections/community/general/index.html), version 13.4.0:
- [modprobe](https://docs.ansible.com/projects/ansible/latest/collections/community/general/modprobe_module.html) module to manage kernel modules.

To install them:
```shell
ansible-galaxy collection install -r requirements.yml
```


Role Variables
--------------

A description of the settable variables for this role (see `defaults/main.yml` and `vars/main.yml`).

### Force reboot
The role never reboots the host by itself. Set `linux_force_reboot: true` to reboot it at the end of the role, after all its changes are applied.
The reboot happens on every run where the variable is true: pass it for a single run (`-e linux_force_reboot=true`) instead of setting it in the inventory.

Use it to restore the kernel defaults after removing a sysctl setting, and to apply sshd `Port`, `ListenAddress` or `AddressFamily` changes on Ubuntu 24.04/26.04.
```yaml
linux_force_reboot: false
```

### Setup hostname
Setup `linux_hostname` variable to configure the hostname on the host.
By default, the variable is set to "empty", so the role does not try to change the hostname currently set on the host.
```yaml
linux_hostname: ""
```

### Remove snapd
Set `linux_remove_snapd: true` to purge the `snapd` package and every installed snap
(`/snap`, `/var/snap` and `/var/lib/snapd` go with it). Meant for Ubuntu, where snapd is
preinstalled; it works on any Debian-based host where snapd is installed, and has no
effect on other distributions.

- The removal runs on every play: if snapd comes back, it is removed again.
- Packages that depend on snapd (e.g. Ubuntu's transitional `firefox`) are removed with it.
- No apt pin is written: snapd can be installed again.
- Users' `~/snap` folders are not removed.

```yaml
linux_remove_snapd: false
```

### Manage packages
Use the list `linux_packages` to specify the packages to be installed or removed.
This role uses [ansible.builtin.package](https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/package_module.html) module to manage packages without the need to specify the package manager module (`apt`, `dnf`, etc.).

For example:
```yaml
linux_packages:
  - python3
  - python3-pip
```

If you need to remove a package, you need to specify both `name=PACKAGE_NAME` and `state=absent` fields.
In this example, the role removes `httpd` package first and then installs `nginx` package:
```yaml
linux_packages:
  - name: httpd
    state: absent
  - nginx
```

### Configure OpenSSH server (`sshd_config`)
Use the dictionary `linux_sshd_config` to set sshd keywords. The role writes them to `/etc/ssh/sshd_config.d/00-ansible.conf`, a file it owns: a key removed from the dictionary is removed from the file, and an empty dictionary removes the file. The main `/etc/ssh/sshd_config` is not edited.

- Values are quoted scalars (`"no"`, `"4"`): unquoted YAML booleans are refused.
- Multi-valued keywords (`Port`, `ListenAddress`, `HostKey`, `AcceptEnv`, ...), `Match` blocks and other advanced settings go into drop-in files (below).
- sshd keeps the first value it reads: the role's file overrides `50-cloud-init.conf` and every drop-in named after `00-ansible.conf`.
- Every file is checked with `sshd -t` before it is written.
- On Ubuntu 24.04/26.04 (socket activation), changes of `Port`, `ListenAddress` or `AddressFamily` take effect at the next reboot: run the role once with `linux_force_reboot: true`, and update `ansible_port` accordingly.

For example:
```yaml
linux_sshd_config:
  PermitRootLogin: "no"
  PasswordAuthentication: "no"
  PubkeyAuthentication: "yes"
```

To upload `sshd_config` drop-in files to the remote host, list them in `linux_sshd_config_dropin_files`.
You can store your drop-in files within `files/` directory of this role, or in a sub-path of your Ansible project's `inventory_dir` path.
Drop-in files on the remote host can be removed by specifying both `file=FILENAME` and `state=absent` fields.

In this example, the drop-in `10-hardening.conf` is uploaded into `/etc/ssh/sshd_config.d/` (for keywords also set in `linux_sshd_config`, the role's file wins, since it is read first), while `50-cloud-init.conf` is removed from the same directory:
```yaml
linux_sshd_config_dropin_files:
  - "{{ inventory_dir }}/host_vars/{{ inventory_hostname }}/sshd_config.d/10-hardening.conf"
  - file: "50-cloud-init.conf"
    state: absent
```

### Disable swap
Setup the variable `linux_disable_swap=true` in order to disable the swap space on the host. This role does not free or remove any configured swap partition.

By default, the value is set to `false`, so the role does not change the current swap configuration (whether it is active or not) on the host:
```yaml
linux_disable_swap: false
```

### Manage a swap file
Use the dictionary `linux_swapfile` to create and configure a swap file on the host.

**IMPORTANT**: This requires to setup variable `linux_disable_swap=false` (default), otherwise the configuration tasks will be skipped.

Here, a description of the supported fields:
- `path` (optional): absolute path to the swap file; if not defined, the default path `/swapfile` is used (see the variable `linux_swapfile_default_path` in `vars/main.yml`);
- `size_mb` (mandatory): size in MB of the swap file;
- `mount_opts` (optional): specify the `fstab` options; if not defined, `fstab` entry is configured with `defaults` option only;
- `state` (optional): whether the swap file should be created (`state=present`, default) or not (`state=absent`).

A minimum required configuration is the following:
```yaml
linux_swapfile:
  size_mb: 4096
```

**NOTE**: When `linux_disable_swap=true`, the swap file exists and `linux_swapfile.state=absent`, the role disables the swap space as planned and removes also the swap file.

To remove the swap file from the host:
```yaml
linux_disable_swap: true
linux_swapfile:
  state: absent
```

### Manage kernel modules (`modprobe`)
Use the list `linux_modprobe_load` to specify the kernel modules to be loaded on the host.

For example:
```yaml
linux_modprobe_load:
  - overlay
  - br_netfilter
```

If you need to specify also the module's parameters, use the field `params` (see `community.general.modprobe` module's parameter called [params](https://docs.ansible.com/projects/ansible/latest/collections/community/general/modprobe_module.html#parameter-params)).

For example:
```yaml
linux_modprobe_load:
  - name: MODULE_NAME
    params: "SPACE_SEPARATED_PARAMS"
```

Use the list `linux_modprobe_blacklist` to specify the kernel modules to be blacklisted on the host.

For example:
```yaml
linux_modprobe_blacklist:
  - usb-storage
```

Modules loaded from the initramfs are not supported: they would need the initramfs to be rebuilt (`update-initramfs -u`), which the role doesn't do.

### Manage kernel settings (`sysctl`)
Use the dictionary `linux_sysctl_params` to set kernel parameters. The role writes them to `/etc/sysctl.d/99-ansible.conf`, a file it owns: a key removed from the dictionary is removed from the file, and an empty dictionary removes the file. `/etc/sysctl.conf` is not edited.

- The role's file overrides the distribution's files and the drop-ins named before `99-ansible.conf`; drop-ins named after it override the role's file.
- Every file is checked with `sysctl -p` before it is written (the check already applies the values).
- Removing a key or a drop-in takes effect at the next reboot: use `linux_force_reboot: true` to restore the kernel defaults.

For example:
```yaml
linux_sysctl_params:
  net.ipv4.ip_forward: "1"
  net.ipv4.conf.all.forwarding: "1"
  net.ipv6.conf.all.forwarding: "1"
```

If you prefer to upload custom `sysctl` dropin files to the remote host, specify them using the list `linux_sysctl_config_dropin_files`.
You can store your dropin files within `files/` directory of this role, or in a sub-path of your Ansible project's `inventory_dir` path.
Dropin files on the remote host can be removed by specifying both `file=FILENAME` and `state=absent` fields.

In this example, the drop-in `10-security.conf` is uploaded into `/etc/sysctl.d/` (for keys also set in `linux_sysctl_params`, the role's file wins, since it is read later), while `99-tuning.conf` is removed from the same directory:
```yaml
linux_sysctl_config_dropin_files:
  - "{{ inventory_dir }}/host_vars/{{ inventory_hostname }}/sysctl.d/10-security.conf"
  - file: "99-tuning.conf"
    state: absent
```


Dependencies
------------

None.


Example Playbook
----------------

```yaml
# Usage:
#   ansible-playbook -l <host/group> linux.yml
---
- name: Manage Linux hosts
  hosts: all
  become: true

  roles:
    - mcaliandro.linux
```


Compatibility
-------------

This role has been tested on these Linux distributions:
- Debian 12/13
- Ubuntu 24.04/26.04

The RedHat family is compatible but untested.


License
-------

Apache License


Author Information
------------------

Created in 2026 by Matteo Caliandro, <mcaliandro.dev@gmail.com>
