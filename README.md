# Ansible Role: [Adaptix C2](https://adaptix-framework.gitbook.io/adaptix-framework) ([Ludus](https://ludus.cloud))

An Ansible Role that installs [Adaptix Framework](https://adaptix-framework.gitbook.io/adaptix-framework) server and/or client and all [Extensions](https://github.com/Adaptix-Framework/Extension-Kit) on a Debian based Linux host.

![Adaptix Framework](docs/adaptix.png)

## Usage

By default the server listens on port `4321` and endpoint `/endpoint` with password `pass`. Any username is accepted. You can change these with role variables, see below.

On the client machine, run the command `adaptixclient` to start the GUI, and then log into the server using the settings above (unless changed via variables).

## Requirements

None.

## Role Variables

Available variables are listed below, along with default values (see `defaults/main.yml`):

```yaml
  ludus_adaptix_c2_version: a4b80bf370f704d6843e69433bfb5c06274f57df # 1.2 21-07-2026
  ludus_adaptix_c2_install_server: false # Set this or the one below to true or the role won't do anything!
  ludus_adaptix_c2_install_client: false
  ludus_adaptix_c2_profile_url:
  ludus_adaptix_c2_profile_raw:
  ludus_adaptix_c2_server_args: # -debug can be used here
  ludus_adaptix_c2_memory_deny_write_execute: false
  ludus_adaptix_c2_go_version: 1.25.4
  ludus_adaptix_c2_port: 4321
  ludus_adaptix_c2_endpoint: /endpoint
  ludus_adaptix_c2_password: pass
  ludus_adaptix_c2_generate_certificate: true
  ludus_adaptix_c2_common_name: localhost
  ludus_adaptix_c2_organization_name: Adaptix C2
  ludus_adaptix_c2_subject_alt_name_array: "DNS:localhost,DNS:127.0.0.1,DNS:::1"
  ludus_adaptix_c2_operators:
    operator1: pass1
  ludus_adaptix_c2_extenders: 
    - https://github.com/JohnDoe/MyExtender.git
  ludus_adaptix_c2_axscripts:
    - url: https://github.com/Adaptix-Framework/Extension-Kit.git
      ax_name: extension-kit.axs
```

## Dependencies

None.

## Example Playbook

```yaml
- hosts: adaptix_server_host
  roles:
    - badsectorlabs.ludus_adaptix_c2
  vars:
    ludus_adaptix_c2_install_server: true

- hosts: adaptix_client_host
  roles:
    - badsectorlabs.ludus_adaptix_c2
  vars:
    ludus_adaptix_c2_install_client: true    
```

## Example Ludus Range Config

```yaml
ludus:
  - vm_name: "{{ range_id }}-adaptix-server"
    hostname: "{{ range_id }}-adaptix"
    template: debian-12-x64-server-template
    vlan: 99
    ip_last_octet: 1
    ram_gb: 4
    cpus: 2
    linux: true
    roles:
      - badsectorlabs.ludus_adaptix_c2
    role_vars:
      ludus_adaptix_c2_install_server: true

  - vm_name: "{{ range_id }}-kali-1"
    hostname: "{{ range_id }}-kali-1"
    template: kali-x64-desktop-template
    vlan: 99
    ip_last_octet: 2
    ram_gb: 4
    cpus: 2
    linux: true
    roles:
      - badsectorlabs.ludus_adaptix_c2
    role_vars:
      ludus_adaptix_c2_install_client: true
```

## License

GPLv3

## Author Information

This role was created by [Bad Sector Labs](https://github.com/badsectorlabs), for [Ludus](https://ludus.cloud/).
