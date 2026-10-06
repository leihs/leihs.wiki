You are advised to install the latest version 7 (`stable` branch). Earlier versions are **neither supported, nor maintained anymore**. If you are still at an older version, please upgrade as soon as possible (see [Upgrades](Upgrades)).

# General prerequisites

* Server running a recent Debian or Ubuntu LTS (referred to as managed node from here on), used exclusively for leihs.
* A Linux or macOS control machine with build tools and [mise](https://mise.jdx.dev/) or [asdf](https://asdf-vm.com/) installed. The deploy scripts set up their own environment, including Ansible. See the [requirements of the Leihs Deploy Project](https://github.com/leihs/leihs_deploy#requirements) for the list of packages.
* Acquaintance with [Ansible](https://docs.ansible.com/).
* SSH access as *root* from the control machine to the managed node (public/private key-pair setup).

# Installing from scratch

See the [Leihs Demo Deployment](https://github.com/leihs/leihs-instance) for an example
and the [Leihs Deploy Project](https://github.com/leihs/leihs_deploy) for details.

# Upgrading the operating system

The playbook `upgrade_bookworm_to_trixie_play.yml` of the [Leihs Deploy Project](https://github.com/leihs/leihs_deploy) upgrades a leihs server from Debian 12 (bookworm) to Debian 13 (trixie), including the upgrade of PostgreSQL from 15 to 16 and the reinstallation of leihs. It backs up the database first and runs against a single host at a time.

# Troubleshooting

Having carefully followed the described steps, Ansible playbooks should run smoothly. However, the world is not perfect, so in case of any troubles you can let us know by [opening an issue](https://github.com/leihs/leihs/issues) and we will try to address it according to our capacity.
