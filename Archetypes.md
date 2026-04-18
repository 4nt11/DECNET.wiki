# Archetypes

An **archetype** is a pre-packaged identity for a decky: a realistic combination
of services, a preferred distro rotation, and a TCP/IP OS fingerprint that makes
a decoy look like a specific class of machine without the user picking each piece
by hand.

Source of truth: `decnet/archetypes.py`.

## INI snippet

```ini
[corp-desktops]
archetype=windows-workstation
amount=4

[edge]
archetype=deaddeck
amount=1
```

See [INI format](INI-Config-Format). Archetypes can also be selected via
`decnet deploy --archetype <slug>` or rotated automatically with
`--randomize-services`.

## Registered archetypes

| Slug | Display name | Services | Preferred distros | nmap_os |
|---|---|---|---|---|
| `windows-workstation` | Windows Workstation | smb, rdp | debian, ubuntu22 | windows |
| `windows-server` | Windows Server | smb, rdp, ldap | debian, ubuntu22 | windows |
| `domain-controller` | Domain Controller | ldap, smb, rdp, llmnr | debian, ubuntu22 | windows |
| `linux-server` | Linux Server | ssh, http | debian, ubuntu22, rocky9, fedora | linux |
| `web-server` | Web Server | http, ftp | debian, ubuntu22, ubuntu20 | linux |
| `database-server` | Database Server | mysql, postgres, redis | debian, ubuntu22 | linux |
| `mail-server` | Mail Server | smtp, pop3, imap | debian, ubuntu22 | linux |
| `file-server` | File Server | smb, ftp, ssh | debian, ubuntu22, rocky9 | linux |
| `printer` | Network Printer | snmp, ftp | alpine, debian | embedded |
| `iot-device` | IoT Device | mqtt, snmp, telnet | alpine | embedded |
| `industrial-control` | Industrial Control System | conpot, snmp | debian | embedded |
| `voip-server` | VoIP Server | sip | debian, ubuntu22 | linux |
| `monitoring-node` | Monitoring Node | snmp, ssh | debian, rocky9 | linux |
| `devops-host` | DevOps Host | docker_api, ssh, k8s | ubuntu22, debian | linux |
| `deaddeck` | Deaddeck (Entry Point) | ssh | debian, ubuntu22 | linux |

## Notes

- `deaddeck` exposes a real interactive SSH shell (not a honeypot emulation) and
  is intended as the internet-facing entry point.
- `industrial-control` uses Conpot to simulate Modbus / S7 / DNP3.
- The `preferred_distros` list is rotated per-decky so a group of the same
  archetype still looks heterogeneous.
- Each archetype's `nmap_os` is applied as network-namespace sysctls on the
  decky's base container. See [OS fingerprint spoofing](OS-Fingerprint-Spoofing).

## See also

- [Services catalog](Services-Catalog)
- [Distro profiles](Distro-Profiles)
- [Networking](Networking-MACVLAN-IPVLAN)
