<!--
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2020-2024 MDAD project contributors
SPDX-FileCopyrightText: 2020-2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024-2026 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Onion Service with C Tor

This is an [Ansible](https://www.ansible.com/) role which installs [Onion Service with C Tor](https://community.torproject.org/onion-services/) with [Onimages](https://gitlab.torproject.org/tpo/onion-services/onimages) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Onion Service is a service that can only be accessed over Tor.

See the project's [documentation](https://community.torproject.org/onion-services/overview/) to learn what Onion Service with C Tor does and why it might be useful to you.

>[!NOTE]
> Please make sure that this role is configured to set up Onion Service with [C Tor](https://gitlab.torproject.org/tpo/core/tor), not [Arti](https://gitlab.torproject.org/tpo/core/arti).

## Adjusting the playbook configuration

To enable Onion Service with C Tor with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# onion_service_tor                                                    #
#                                                                      #
########################################################################

onion_service_tor_enabled: true

########################################################################
#                                                                      #
# /onion_service_tor                                                   #
#                                                                      #
########################################################################
```

### Configure `torrc`

To run Onion Service with C Tor, it is necessary to adjust the configuration file of Tor (`torrc`) by adding the following configuration to your `vars.yml` file, so that incoming traffic is transferred to services:

```yaml
onion_service_tor_services_list:
  - dir: YOUR_SERVICE_DIRECTORY_HERE
    port: VIRTUAL_PORT_NUMBER_HERE
    service: YOUR_SERVICE_NAME_HERE:YOUR_SERVICE_PORT_HERE
```

Make sure to replace each placeholder with actual values.

You can set any string to `YOUR_SERVICE_DIRECTORY_HERE`. Please note that the string will be the name of a directory inside the one specified to `onion_service_tor_services_list_base_path` (the default `/var/lib/tor/` directory inside the container). After running the installation command, the directory will contain the Onion Service key and `hostname` file. As the directory is bind-mounted, these files are maintained on the host machine.

For example, you can run an Onion Service with the virtual port 80 for `httpd:80` on the same network as C Tor by adding the following configuration to your `vars.yml` file. Running multiple services is possible as long as they are on the same network:

```yaml
onion_service_tor_services_list:
  - dir: server
    port: 80
    service: httpd:80
  - dir: …
    port: 80
    service: …
```

Alternatively, you can completely redefine `torrc` by using `onion_service_tor_torrc_custom`.

### Extending the configuration

There are some additional things you may wish to configure about the component.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Onion Service with C Tor becomes available.

Refer to [this page](https://community.torproject.org/onion-services/advanced/) for advanced usage of Onion Service including [vanity addresses](https://community.torproject.org/onion-services/advanced/vanity-addresses/).

### Outputting Onion Service hostname

The Onion Service's hostname is written on the file named `hostname` inside a directory in `onion_service_tor_data_path`. You can output the hostname by running the playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=print-hostname-onion-service-tor
```

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu onion-service-tor` (or how you/your playbook named the service, e.g. `mash-onion-service-tor`).
