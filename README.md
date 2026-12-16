
This repository holds a number of ansible scripts that I've found useful for configuring various systems.


## Preparation

The scripts assume that there is a specific user (`ansibleadmin`) available on the host that is to be managed and that the local user running the script can log in over SSH as that user without entering a password. The `prepare_ansible_target` script is used to create this environment on the host to be managed. When this script is used, you have to specify an account with sudo capability on the managed host. To run  this script against a host with IP address **HOST-IP** that has a sudo-capable account **USER**, do this:

'ansible-playbook prepare_ansible_target.yml -i **HOST-IP**, -u **USER** --ask-pass --ask-become-pass`

Note that the **HOST-IP** *must* be followed by a comma.

## Installing a role or playbook

Run `ansible-playbook` from the repository directory, specifying the playbook that applies the role or performs the required configuration.

### Remote host

To run a playbook against a remote host, specify the host as an inline inventory, along with the SSH user:

```bash
ansible-playbook -i HOST-IP, -u USER PLAYBOOK.yml --ask-pass --ask-become-pass
```

The trailing comma after `HOST-IP` is intentional. It tells Ansible that the inventory contains a single host rather than naming an inventory file.

Ansible prompts for the SSH password and the privilege-escalation (sudo) password.

### Localhost

To run a playbook against the machine on which the repository is checked out, use a local connection:

```bash
ansible-playbook -i localhost, -c local PLAYBOOK.yml --ask-become-pass
```

This runs Ansible directly on the local machine without connecting over SSH. Ansible prompts for the privilege-escalation password.


## Available Roles and Playbooks

This table lists the available roles and the platforms on which they have been tested.


|                                                              |                |          |       | Linux Mint | Linux Mint | Ubuntu | Ubuntu | Ubuntu | Debian | Debian | CentOS | CentOS |
|--------------------------------------------------------------|----------------|----------|-------|------------|------------|--------|--------|--------|--------|--------|--------|--------|
| Name                                                         | Role/ Playbook | Molecule | Tests |    20.1    |    19.1    | 20.04  | 18.04  | 16.04  |   10   |    9   |    8   |    7   |
|--------------------------------------------------------------|----------------|----------|-------|------------|------------|--------|--------|--------|--------|--------|--------|--------|
| [anki](roles/anki/README.md)                                 |      Role      |     Y    |   Y   |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [collaboration_tools](roles/collaboration_tools/README.md)   |      Role      |     Y    |   Y   |      Y     |      Y     |    Y   |    Y   |    N   |    Y   |    Y   |    N   |    N   |
| [developer_tools](roles/developer_tools/README.md)           |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [document_tools](roles/document_tools/README.md)             |      Role      |     Y    |   Y   |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [home_common](roles/home_common/README.md)                   |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [home_station](home_station.README.md)                       |    Playbook    |     -    |   -   |      -     |      -     |    -   |    -   |    -   |    -   |    -   |    -   |    -   |
| [imagemagick_fixup](roles/imagemagick_fixup/README.md)       |      Role      |     Y    |   Y   |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [image_manipulation](roles/image_manipulation/README.md)     |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    N   |    N   |
| [japanese](roles/japanese/README.md)                         |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    N   |    N   |
| [mediawiki](roles/mediawiki/README.md)                       |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    N   |    Y   |    N   |    N   |    N   |
| [molecule](roles/molecule/README.md)                         |      Role      |     Y    |       |      Y     |      N     |    Y   |    N   |    N   |    Y   |    N   |    N   |    N   |
| [mysql](roles/mysql/README.md)                               |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    N   |    Y   |    N   |    N   |    N   |
| [nix](roles/nix/README.md)                                   |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [ntp_client](roles/ntp_client/README.md)                     |      Role      |     Y    |       |      N     |      N     |    Y   |    Y   |    Y   |    Y   |    Y   |    N   |    N   |
| [nvme_cli](roles/nvme_cli/README.md)                         |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [php](roles/php/README.md)                                   |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [ploticus](roles/ploticus/README.md)                         |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [prepare_ansible_target](prepare_ansible_target.README.md)   |    Playbook    |     -    |   -   |      -     |      -     |    -   |    -   |    -   |    -   |    -   |    -   |    -   |
| [rust](roles/rust/README.md)                                 |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [tang_nano_dev](roles/tang_nano_dev/README.md)               |      Role      |     -    |       |            |            |        |        |        |        |        |        |        |
| [visual_studio_code](roles/visual_studio_code/README.md)     |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [vagrant](roles/vagrant/README.md)                           |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [virtualbox](roles/virtualbox/README.md)                     |      Role      |     Y    |   Y   |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [visual_studio_code](roles/visual_studio_code/README.md)     |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [vmware_host](vmware_host.README.md)                         |    Playbook    |     -    |   -   |      -     |      -     |    -   |    -   |    -   |    -   |    -   |    -   |    -   |
| [vmware_player](roles/vmware_player/README.md)               |      Role      |     Y    |   Y   |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    N   |    N   |
| [vpn_station](vpn_station.README.md)                         |    Playbook    |     -    |   -   |      -     |      -     |    -   |    -   |    -   |    -   |    -   |    -   |    -   |
| [webserver](roles/webserver/README.md)                       |      Role      |     Y    |       |      Y     |      Y     |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |    Y   |
| [work_station](work_station.README.md)                       |    Playbook    |     -    |   -   |      -     |      -     |    -   |    -   |    -   |    -   |    -   |    -   |    -   |


## Testing

Some roles include automated tests using [Molecule](https://ansible.readthedocs.io/projects/molecule/). See [Testing](docs/testing.md) for instructions on setting up the test environment and running tests.
