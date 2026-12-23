# Ansible role for Gatus

An Ansible role for deploying and operating
* **Gatus** - an automated status pages with real-time uptime monitoring and event alerting to multiple channels (more info here: https://gatus.io/)

> [!NOTE]
> It is mainly used by the project [Cloudia as foreman](https://github.com/0x01af/cloudia-4man) - but it's also usable by your own project.

## Deployment Options
This role can deploy and operate following options:
* self-hosted Kubernetes deployment

> [!IMPORTANT]
> Please configure the role by setting the corresponding variables in your inventory.

## Playbook Actions
The project **Cloudia as foreman** can control Ansible plays by setting variable `playbook_action`. This role provides tasks for following `playbook_action`:
| `playbook_action` Value | Description |
| --- | --- |
| **bootstrap** (default) | install/update/configure, it's the production-ready default behavior |
| **housekeeping** | save/backup/clean logs/remove temporary |
| **shutdown** | save/backup/stop |
| **uninstall** | save/backup/stop/uninstall/remove files |

> [!NOTE]
> If your own project doesn't use `playbook_action`, than the Ansible role works as expected: It only bootstraps the options.

## Configuration
Customize the deployed software by overriding the role's variables in your inventory.

> [!IMPORTANT]
> Ensure you mirror the dictionary structure defined in `defaults/main.yaml`.

| Variable | Default Value | Description |
| --- | --- | --- |
| version | 'v5.37.0' | Pinned version of Gatus, which should be installed (see available versions at https://github.com/TwiN/gatus). |
| namespace | "test" | Please change to mode 'prod' as soon as your productive usage starts. It means, that some configuration will be activated (e.g. cert-manager rolls out a public valid certificate). |
| frontend.fqdn | "gatus.local" | FQDN of Gatus Frontend |

## Requirements
This role needs following prerequisites:
* none (no dependencies & no specific environment)

## Author
Get in contact with me by visiting my Github profile, and start a PR:
Olaf Sonderegger (github.com/0x01af)
