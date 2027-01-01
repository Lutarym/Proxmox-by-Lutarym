# Proxmox VE by Lutarym

**English** · [Deutsch](README.de.md) · [Français](README.fr.md) · [日本語](README.ja.md)

Home Assistant integration for Proxmox VE. Monitors nodes, virtual machines, LXC containers and storages and lets you control guests.

The interface is available in German, English, French and Japanese.

## How up to date is the data?

The Proxmox API has no push mechanism for resource data. There is no WebSocket and no event subscription through which Proxmox would report values to Home Assistant on its own. This integration therefore queries the values at a fixed interval (polling).

Default interval: 30 seconds, adjustable between 5 and 3600 seconds.

In practice this means:

* A status change of a VM appears in Home Assistant after half an interval on average, and after a full one at the latest.
* After pressing a control button the data is queried again immediately, so the state updates without waiting.
* The CPU values that Proxmox provides are already averages from the RRD system of Proxmox, not snapshots. A very short polling interval therefore does not make these values more accurate, it only increases the load on the Proxmox host.

Less than 10 seconds rarely makes sense.

## Installation

### Via HACS

1. Open HACS, the menu at the top right, then *Custom repositories*
2. Enter the URL `https://github.com/Lutarym/Proxmox-by-Lutarym`, category *Integration*
3. Search for *Proxmox VE by Lutarym* and install it
4. Restart Home Assistant

### Manual

Copy the folder `custom_components/lutarym_proxmox` into your own `config` directory so that the path `config/custom_components/lutarym_proxmox/manifest.json` exists. Then restart Home Assistant.

## Creating an API token in Proxmox

A token is preferable to a password because it needs no ticket refresh and the rights can be limited tightly.

1. In Proxmox, create a user under *Datacenter, Permissions, Users*, for example `homeassistant` in the realm `pve`
2. Under *Datacenter, Permissions, API Tokens* click *Add*, select the user and enter a token ID, for example `ha`
3. Untick *Privilege Separation*, otherwise the token inherits no rights
4. Copy the secret that is shown immediately, it is only displayed once
5. Under *Datacenter, Permissions* assign the role `PVEAuditor` to the user on the path `/`

`PVEAuditor` is sufficient for reading only. The control buttons additionally need `VM.PowerMgmt`.

## Setup in Home Assistant

Under *Settings, Devices & services, Add integration* search for *Proxmox VE by Lutarym*. The setup has three steps.

### Step 1, connection

| Field | Meaning | Default |
| --- | --- | --- |
| Host or IP address | IP or host name, without `https://` | |
| Port | Port of the Proxmox web interface | 8006 |
| Username | without the realm, so `homeassistant` instead of `homeassistant@pve` | |
| Realm | `pam` for local system users, `pve` for users created in Proxmox | pam |
| Authentication | API token or password | API token |
| Token ID and token secret | when signing in with a token | |
| Password | when signing in with a password | |
| Verify SSL certificate | untick for a self-signed certificate | on |
| Request timeout | Seconds to wait for a response before a query counts as failed. Increase it for remote or heavily loaded hosts. | 20 s |

### Step 2, resources

The integration reads all existing nodes, VMs, containers and storages.

| Field | Meaning | Default |
| --- | --- | --- |
| Nodes, virtual machines, LXC containers, storages | Only the ticked resources are queried and created as devices. | all |
| Automatically add new resources | See below, “New and deleted VMs”. | on |
| Include templates | VM and container templates never run and report no usage, their sensors would stay empty. | off |

### Step 3, polling and cleanup

| Field | Meaning | Default | Range |
| --- | --- | --- | --- |
| Update interval | Seconds between two queries. Determines how up to date the data is, see above. | 30 s | 5 to 3600 |
| Keep removed resources for | Days until deletion, see below, “New and deleted VMs”. | 14 d | 0 to 365 |
| Create control buttons | Start, stop and restart for VMs and containers. Needs the right `VM.PowerMgmt`. Turn off for a read-only token. | on | |
| Fetch node details | Provides load, IO wait, swap, root file system and kernel version. Costs one additional API call per node and cycle. Turn off for large clusters. | on | |
| Failed task window | Hours that the sensor for failed tasks looks back. | 24 h | 1 to 720 |

### Changing settings later

Everything except the connection data can be changed with *Configure* on the integration. A menu with the two areas *Resources* and *Polling and cleanup* appears there. The integration reloads after saving.

The connection data itself is changed with *Re-authenticate*, which Home Assistant also offers on its own as soon as Proxmox rejects the credentials.

If you turn off *Create control buttons* later, the existing buttons do not disappear from the registry immediately but are shown as unavailable. They can be deleted there by hand.

## New and deleted VMs

If you create a new VM, container, node or storage in Proxmox, the corresponding entities appear by themselves with the next query. No restart and no reload of the integration is needed. With an interval of 30 seconds this takes half a minute at most.

If a resource disappears, its device is not deleted immediately but only marked at first. Only if it does not return within the configured retention time are the device and entities removed. The default is 14 days, adjustable between 0 and 365.

This way a migration to another node, a restore from a backup or longer maintenance survives the absence without losing the history and the links to automations. If the resource returns within the period, the mark is removed and the entities are simply available again.

The period is stored in Home Assistant and continues across a restart, so a restart does not extend it. Which resources are currently marked and how many days they have left is shown in the diagnostics export under `pending_removal`.

If a query fails, for example because the Proxmox host is restarting, nothing is marked or deleted. Only a successful query that no longer contains the resource starts the period.

With a value of 0, deletion happens immediately with the first successful query without the resource.

The behaviour is controlled by the switch *Automatically add new resources*:

**On, default.** What you untick in the selection is excluded permanently. Everything else is monitored, including anything created later. If you do not want to see a certain VM, untick it under *Configure* and its device disappears with the next query.

**Off.** Only the explicitly ticked resources are monitored. A new VM stays invisible until you add it under *Configure*. This makes sense if short-lived VMs that Home Assistant should not see are created regularly on the host.

If a VM was removed after the retention time and later reappears under the same VMID, it is treated as a new resource and gets fresh entities.

## Entities

### Node

CPU, CPU cores, memory in percent and bytes, disk in percent and bytes, load over 1, 5 and 15 minutes, IO wait, swap, root file system, kernel version, Proxmox version, last boot, online status.

### Virtual machine and container

CPU, CPU cores, memory in percent and bytes, disk in percent and bytes, data read and written, network data received and sent, last boot, status as text, running state.

### Storage

Usage in percent, used, free, total, problem indicator.

### Cluster

Failed tasks of the last 24 hours, with the last ten errors as an attribute.

### Control

For VMs: start, shut down, stop, restart, reset, suspend, resume.
For containers: start, shut down, stop, restart.

Buttons are hidden if they make no sense in the current state. The start button cannot be used while a VM is running, and the stop button cannot be used for a stopped one. Templates get no usable buttons.

Some entities are deliberately created as disabled, such as reset and suspend and the total sizes. They can be enabled in the entity settings.

## Known limitations

* **The disk usage of QEMU VMs is always 0.** Proxmox does not know the usage inside a VM unless the QEMU guest agent provides data. This is how the Proxmox API works, not a fault of the integration. For LXC containers and storages the value is correct.
* **Network and disk counters jump back to 0** when a guest restarts. The counters run from the start of the guest, not from the start of the host. The sensors are therefore declared as `total_increasing` so that the statistics in Home Assistant handle the reset correctly.
* **Temperatures and S.M.A.R.T. values** are not read. Both are only available through the API with elevated rights and, depending on the hardware, unreliably.
* A node that is offline provides no detailed status. Load, swap and kernel version are then *unavailable*, while the basic values from the cluster query remain.

## Troubleshooting

**Credentials rejected.** Enter the username without the realm and select the realm separately. Check whether *Privilege Separation* was unticked when the token was created and whether the user has a role on the path `/`.

**Server not reachable.** For a self-signed certificate untick *Verify SSL certificate*. Check the port, the default is 8006.

**Buttons do not respond.** The user lacks `VM.PowerMgmt`. With `PVEAuditor` alone only reading is possible.

**No values.** Under *Configure* check whether the resource in question is selected.

The diagnostics export on the integration helps with bug reports. Credentials are masked in it.

## Tests

The folder `tests` contains five scripts that check the integration against a simulated Proxmox server, without needing a real server.

```
python3 -m venv .venv
.venv/bin/pip install homeassistant proxmoxer
.venv/bin/python tests/test_integration.py
.venv/bin/python tests/test_entities.py
.venv/bin/python tests/test_dynamic.py
.venv/bin/python tests/test_grace.py
.venv/bin/python tests/test_options.py
```

Among other things they check how the API calls are built, the data processing, the effect of the include and exclude lists, the calculation of all sensor values including edge cases, the uniqueness of the entity IDs, the mapping of HTTP errors and the completeness of the translations.

`test_dynamic.py` covers later additions: new VM, new container, new node, new storage, no duplicates with repeated queries, and that nothing is created when a query fails.

`test_options.py` covers the setup parameters: that every field appears in one of the three steps, none is asked twice, every default is within its limits, existing values are prefilled correctly, secrets are never prefilled, and that every switch has a measurable effect, for example the detail query on the number of API calls.

`test_grace.py` covers the retention time with a simulated clock: marking when a resource disappears, no deletion shortly before the end, deletion afterwards, return within the period, the period continuing across a restart, immediate deletion with 0 days, and that a disturbed connection triggers nothing.

## Requirements

Home Assistant 2024.11 or later, Proxmox VE 7 or 8, `proxmoxer` 2.3.0 is installed automatically.

## License

GNU General Public License v3.0 (GPL-3.0), see LICENSE
