# pfSense + Wazuh Integration

Custom decoders and rules for decoding and categorizing pfSense `filterlog`
events in Wazuh.

## How it works

1. pfSense forwards `filterlog` syslog to the Wazuh agent (`/var/log/filter.log`).
2. `pfsense_decoders.xml` parses the CSV-style filterlog fields:
   `rule_number, sub_rule, anchor, tracker, interface, reason, action, direction, ip_version, srcport, dstport, protocol`.
3. `pfsense_rules.xml` matches `action=block` (parent rule `100100`) and
   categorizes blocks by direction/interface into groups (WAN inbound, VLAN
   isolation, VPN, management access, etc.).
4. `pfsense_suppression.example.xml` shows how to silence specific pfSense
   tracker IDs (noise suppression).

## Requirements

- pfSense with remote syslog forwarding enabled to the Wazuh agent.
- `filterlog` format (default pfSense firewall log format).
- Wazuh 4.x.

## Installation

Copy the files into your Wazuh manager:

```bash
# Decoders
cp decoders/pfsense_decoders.xml /var/ossec/etc/decoders/

# Rules
cp rules/pfsense_rules.xml /var/ossec/etc/rules/

# Optional: noise suppression (adapt tracker IDs first!)
cp rules/pfsense_suppression.example.xml /var/ossec/etc/rules/pfsense_suppression.xml

# Reload
/var/ossec/bin/wazuh-control restart