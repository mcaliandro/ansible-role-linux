Ansible role for Linux hosts
=========

This role provides a generic management of Linux hosts. Here, a list of supported actions:
- installation and removal of packages;
- removal of snapd and all snaps;
- setup of the hostname;
- OpenSSH server settings and drop-in files;
- loading and blacklisting of kernel modules (`modprobe`);
- kernel settings and drop-in files (`sysctl`);
- creation and removal of a swap file;
- optional hardening presets for sshd and sysctl;
- reboot on request (`linux_force_reboot`).


Requirements
------------

On the control node:
- ansible-core 2.18 or newer (required by the pinned `community.general` 13.4.0);
- the collections in `requirements.yml`:
  - [ansible.posix](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/index.html) 2.2.2, for the [mount](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/mount_module.html) module (swap file in `fstab`);
  - [community.general](https://docs.ansible.com/projects/ansible/latest/collections/community/general/index.html) 13.4.0, for the [modprobe](https://docs.ansible.com/projects/ansible/latest/collections/community/general/modprobe_module.html) module (kernel modules).

  To install them:
  ```shell
  ansible-galaxy collection install -r requirements.yml
  ```

On the host:
- a standard base system with `coreutils`, `util-linux`, `kmod` and `procps` (`procps-ng` on RedHat), present on every supported release;
- `openssh-server`, when `linux_sshd_config` or `linux_sshd_config_dropin_files` is set: add it to `linux_packages` if needed, since packages are installed before the sshd tasks.


Role Variables
--------------

The variables you can set are in `defaults/main.yml`, with their default values, and are described below.
The role checks them before it changes the host: a wrong value or a misspelled field stops the run.

### Force reboot
The role never reboots the host by itself. Set `linux_force_reboot: true` to reboot it at the end of the role, after all its changes are applied.
The reboot happens on every run where the variable is true: pass it for a single run (`-e linux_force_reboot=true`) instead of setting it in the inventory.

Use it to restore the kernel defaults after removing a sysctl setting, and to apply sshd `Port`, `ListenAddress` or `AddressFamily` changes on Ubuntu 24.04/26.04.
```yaml
linux_force_reboot: false
```

### Set up the hostname
Set `linux_hostname` to configure the hostname on the host.
By default, the variable is empty, so the role does not change the hostname currently set on the host.
```yaml
linux_hostname: ""
```

### Remove snapd
Set `linux_remove_snapd: true` to purge the `snapd` package and every installed snap (`/snap`, `/var/snap` and `/var/lib/snapd` go with it).
Meant for Ubuntu, where snapd is preinstalled; it works on any Debian-based host where snapd is installed, and has no effect on other distributions.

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

Fields:
- `name` (mandatory): name of the package;
- `state` (optional): `present` (default), `absent` or `latest`.

For example:
```yaml
linux_packages:
  - name: python3
  - name: python3-pip
```

In this example, the role removes `httpd` package first and then installs `nginx` package:
```yaml
linux_packages:
  - name: httpd
    state: absent
  - name: nginx
```

### Configure OpenSSH server (`sshd_config`)
Use the dictionary `linux_sshd_config` to set sshd keywords. The role writes them to `/etc/ssh/sshd_config.d/10-ansible.conf`, a file it owns: a key removed from the dictionary is removed from the file, and an empty dictionary removes the file. The main `/etc/ssh/sshd_config` is not edited.

- Values are quoted scalars (`"no"`, `"4"`): unquoted YAML booleans are refused.
- Multi-valued keywords (`Port`, `ListenAddress`, `HostKey`, `AcceptEnv`, ...), `Match` blocks and other advanced settings go into drop-in files (below).
- sshd reads the drop-ins in name order and keeps the first value it reads: files named before `10-ansible.conf` override the role's file, files named after it (such as `50-cloud-init.conf`) don't.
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

Fields:
- `file` (mandatory): the file to upload, or the name of the file to remove. Each name can be listed only once and can't be `10-ansible.conf`; a file to upload must exist and its name must end in `.conf`;
- `state` (optional): `present` (default) or `absent`.

In this example, the drop-in `20-hardening.conf` is uploaded into `/etc/ssh/sshd_config.d/` (named after `10-ansible.conf`, so `linux_sshd_config` takes precedence for the same keywords), while `50-cloud-init.conf` is removed from the same directory:
```yaml
linux_sshd_config_dropin_files:
  - file: "{{ inventory_dir }}/host_vars/{{ inventory_hostname }}/sshd_config.d/20-hardening.conf"
  - file: "50-cloud-init.conf"
    state: absent
```

### Manage kernel modules (`modprobe`)
Use the list `linux_modprobe_load` to specify the kernel modules to be loaded on the host.

Fields:
- `name` (mandatory): name of the module;
- `params` (optional): parameters of the module, separated by spaces.

For example:
```yaml
linux_modprobe_load:
  - name: overlay
  - name: br_netfilter
```

The role loads each module and makes it persistent: `/etc/modules-load.d/<module>.conf`, plus `/etc/modprobe.d/<module>.conf` with its `params`.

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

The role writes `/etc/modprobe.d/ansible_blacklist.conf` and unloads each module: a module in use makes the run fail. An empty list removes the file.

Modules loaded from the initramfs are not supported: they would need the initramfs to be rebuilt (`update-initramfs -u`), which the role doesn't do.

### Manage kernel settings (`sysctl`)
Use the dictionary `linux_sysctl_params` to set kernel parameters. The role writes them to `/etc/sysctl.d/90-ansible.conf`, a file it owns: a key removed from the dictionary is removed from the file, and an empty dictionary removes the file. `/etc/sysctl.conf` is not edited.

- Files in `/etc/sysctl.d/`, `/run/sysctl.d/` and `/usr/lib/sysctl.d/` are applied in name order and the last value wins: files named after `90-ansible.conf` (such as `99-sysctl.conf`, the link to `/etc/sysctl.conf`, or a distribution's `99-*` file) override the role's file.
- Values are numbers or quoted strings: unquoted YAML booleans are refused.
- Every file is checked with `sysctl -p` before it is written (the check already applies the values).
- Removing a key or a drop-in takes effect at the next reboot: use `linux_force_reboot: true` to restore the kernel defaults.

For example:
```yaml
linux_sysctl_params:
  net.ipv4.ip_forward: "1"
  net.ipv4.conf.all.forwarding: "1"
  net.ipv6.conf.all.forwarding: "1"
```

To upload `sysctl` drop-in files to the remote host, list them in `linux_sysctl_config_dropin_files`.
You can store your drop-in files within `files/` directory of this role, or in a sub-path of your Ansible project's `inventory_dir` path.

Fields:
- `file` (mandatory): the file to upload, or the name of the file to remove. Each name can be listed only once and can't be `90-ansible.conf`; a file to upload must exist and its name must end in `.conf`;
- `state` (optional): `present` (default) or `absent`.

In this example, the drop-in `10-security.conf` is uploaded into `/etc/sysctl.d/` (named before `90-ansible.conf`, so `linux_sysctl_params` takes precedence for the same keys), while `99-tuning.conf` is removed from the same directory:
```yaml
linux_sysctl_config_dropin_files:
  - file: "{{ inventory_dir }}/host_vars/{{ inventory_hostname }}/sysctl.d/10-security.conf"
  - file: "99-tuning.conf"
    state: absent
```

### Manage a swap file
Use the dictionary `linux_swapfile` to create or remove one swap file. The role manages only this file: zram, swap partitions and LVM swap are left alone.

Fields:
- `path` (mandatory, unless the dictionary is empty): absolute path to the swap file;
- `size_mb` (mandatory with `state: present`): size in MiB, an integer greater than 0;
- `mount_opts` (optional): options of the `fstab` line, `defaults` if not set;
- `state` (optional): `present` (default) or `absent`.

With `state: present`, the role creates the file if it's missing (`dd`, `root:root` `0600`, `mkswap`), enables it and adds it to `fstab`. On later runs it only repairs what is missing (owner and mode, `swapon`, the `fstab` line). If building the file fails, the role deletes it and fails.

```yaml
linux_swapfile:
  path: /swapfile
  size_mb: 4096
```

With `state: absent`, the role disables the file (`swapoff`), removes its `fstab` line and deletes it. `swapoff` fails when the memory can't hold the pages in the swap file: then nothing is deleted.

```yaml
linux_swapfile:
  path: /swapfile
  state: absent
```

- **Resize:** the role fails if the file exists with a different size. Apply `state: absent`, then `state: present` with the new size. No reboot is needed.
- **Change of `path`:** the old file stays active and in `fstab`. Remove it first with `state: absent` at the old path.
- **Interrupted run:** if the connection is lost while the file is being built, `swapon` can later fail with "read swap header failed". Apply `state: absent`, then `state: present`.
- **btrfs** is not supported: the role fails if the file's directory is on btrfs.

### Hardening presets
The role ships two optional drop-ins in its `files/` directory:
- `20-sshd-hardening.conf`: key-only login, no root login, shorter login timeouts, verbose logging, weak key exchanges and MACs removed from the defaults.
- `60-sysctl-hardening.conf`: no ICMP redirects or source routing, logging of martian packets, kernel pointers and `dmesg` hidden from unprivileged users, no core dumps of setuid programs. It needs IPv6 enabled: on hosts booted with `ipv6.disable=1` the file is refused.

They are applied only if you list them:
```yaml
linux_sshd_config_dropin_files:
  - file: "20-sshd-hardening.conf"
linux_sysctl_config_dropin_files:
  - file: "60-sysctl-hardening.conf"
```

Each file says in its comments which guidelines it follows and what a CIS audit still needs. They don't make a host compliant on their own.
`linux_sshd_config` and `linux_sysctl_params` take precedence over the presets for the same keys (see the order rules above).

**Warning:** the sshd preset turns off password and root login. Make sure the user Ansible connects with has an SSH key and is not `root`, or override with `linux_sshd_config` (e.g. `PermitRootLogin: "prohibit-password"`).

For kernel modules, an example `linux_modprobe_blacklist` with rarely used filesystems and network protocols (CIS):
```yaml
linux_modprobe_blacklist:
  - cramfs
  - freevxfs
  - hfs
  - hfsplus
  - jffs2
  - firewire-core
  - dccp
  - rds
  - tipc
```

Other CIS items are left out on purpose: `squashfs` (built into the Ubuntu kernel, so it can't be unloaded; needed by snaps), `udf` (Azure provisioning, ISO images), `overlay` (Docker, containerd), `sctp` (Kubernetes SCTP Services), `usb-storage` (USB disks on physical hosts). The role unloads every blacklisted module: a module in use makes the run fail.


Dependencies
------------

None.


Example Playbook
----------------

The role restarts sshd and reloads sysctl through handlers. If a task fails on a host, Ansible skips handlers already notified: it's recommended to set `force_handlers: true` in the play.

```yaml
# Usage:
#   ansible-playbook -l <host/group> linux.yml
---
- name: Manage Linux hosts
  hosts: all
  become: true
  force_handlers: true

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

Apache-2.0 (see `LICENSE`).


Author Information
------------------

Created in 2026 by Matteo Caliandro, <mcaliandro.dev@gmail.com>
