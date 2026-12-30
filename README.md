firewall
=========

Ansible role to configure firewalling.

Comments
------------
If you need POSTROUTEING, PREROUTING (NAT) or FORWARD rules, don't use UFW. UFW only defines input rules. forward is allowed always and NAT is defined in "before.rules" wich is effectively plain IPTables.

UFW also depends on you deleting rules you no longer need. It does not define a definitive state of your IP Tables without flushing it. So of you want to fully define your firewall with this role, use IP Tables (the default).

Ipset is also supported but not documented.

Role Variables
--------------
Firewall configuration is a merged result of the following dicts:
- firewall
- firewall1
- firewall2
- firewall3
- firewall4
You can use this to configure defaults on multiple levels like all, different (sub)groups and the host. The higher the number, te higher the precedence. Lists (like rules) wil be merged.

Platforms
---------
- Ubuntu: iptables. Rules in `/etc/iptables/rules.v4|v6`, iptables-persistent.
- RHEL/Rocky 9 and 10: firewalld, see below.

The variables are the same on both.

RedHat (firewalld)
------------------
The rules become rich rules in the zone `drop`, which is made the default zone; each set in
`ipset_rules`/`ipset_files` becomes a firewalld ipset. Files in `/etc/firewalld`:
`zones/drop.xml`, `ipsets/<name>.xml` and `DefaultZone` in `firewalld.conf`.

- All files are written first and then loaded with one `firewall-cmd --reload`. New
  connections are dropped while it reloads, established ones stay. On the first run the
  zone of the image (often `public`, SSH open to everybody) is active until that reload.
- Rules are applied in the same order as with iptables: sorted by comment.
- The iptables, ip6tables and ipset services that version 1.3.0 used here are disabled.
- Overlapping networks in a `hash:net` set are merged, firewalld refuses them.
- The role stops before it changes anything when the config uses something that only works
  with iptables: `dockerhost`, `firewall_nat`, `raw_rules`, `chains`, `nic`, a direction other
  than `in`, an `output_policy` other than ACCEPT, a `policy` other than allow/deny/REJECT, or
  `src_port` and `dst_port` in one rule.
- The role stops when an `en*`/`eth*` interface is in another zone than `drop`, because the
  rules do not apply to it. Remove the zone from its NetworkManager connection.
- The saved config is validated before the reload. When that fails (e.g. an invalid address)
  the running rules stay active, but fix it before a reboot: firewalld then skips the invalid
  rule or starts with its stock config.
- Rules that are no longer in the variables are removed. The file of a removed set stays in
  `/etc/firewalld/ipsets`; that is harmless, no rule uses it.
- Other zones, policies and direct rules are not managed. firewalld itself also allows IPv6
  neighbour discovery.

ICMP
----
A rule with `proto: icmp` allows every ICMP type. Limit it with `icmp_type`, one type per rule:

```
- comment: "Allow ping"
  proto: icmp
  icmp_type: echo-request
```

- Allowing only ping is enough for most hosts: ICMP errors about their own connections (like
  "fragmentation needed", for path MTU discovery) are accepted as related traffic.
- That does not work for traffic with `policy: NOTRACK` in `raw_rules`. Such a host also needs
  a rule with `icmp_type: fragmentation-needed`.
- It also stops forged ICMP errors that belong to no connection, like the ones for
  CVE-2026-157840 (ConfusedTCP). Hosts that allow `fragmentation-needed` still accept those.
- Do not limit `ipv6-icmp` to ping: IPv6 needs neighbour discovery and "packet too big".
- Use a name that both iptables and firewalld know. It is not supported with `firewall_ufw`.

IPv6
----
- `firewall_enable_ipv6` (default `false`): enable IPv6 and load `rulesv6`. When false,
  IPv6 is disabled with sysctl. On RedHat also `ipv6.method` in the NetworkManager profile of
  the `eth*`/`en*` interfaces, because NetworkManager would enable it again at boot.
  On Ubuntu a drop-in for systemd-networkd does the same for the `eth*`/`ens*` interfaces:
  `/etc/systemd/network/10-netplan-<interface>.network.d/99-firewall.conf`. It needs netplan
  with the interface name as id, and does not help when netplan has a static IPv6 address.
- The sysctl values, except `ip_forward=0`, are in `/etc/sysctl.d/99-z-firewall.conf`. Up to
  1.4.0 that was `/etc/sysctl.conf`, which Ubuntu 26.04 no longer reads at boot. Old lines
  are left in there.
- `firewall_ipv6_keep_lo` (default `false`): with IPv6 disabled, keep it on `lo`, so `::1`
  works (needed by e.g. FreeIPA).

Drift check
-----------
RedHat: when the running zone `drop`, its ipsets or the default zone differ from the saved
config, firewalld is reloaded. reject/drop rules without a priority (bans of fail2ban) are
ignored; a reload does remove them, so fail2ban (if running) is restarted.

Ubuntu: on every run the running filter table is compared with the saved rules; when they
differ the saved rules are loaded again. Chains other tools manage are left out of the
comparison, so they are not wiped:
- `firewall_drift_ignore` (default `['f2b-']`): chain prefixes to leave out. Setting it
  replaces the list, so keep `f2b-`.
- On dockerhosts Docker's own chains, its jumps and its FORWARD rules for `docker0` /
  `br-<id>` are left out too; the contents of `DOCKER-USER` are compared.

Only the filter table is reloaded. A reload restarts fail2ban (if running) and, on
dockerhosts, Docker, because the restore removes their chains. Set `no_restart` to skip
the Docker restart.

Docker hosts
------------
Set `dockerhost: true` in the firewall config. Docker manages its own chains (v4 and v6);
this role manages the policy in `DOCKER-USER`:
1. established/related traffic returns;
2. your rules with `direction: DOCKER-USER` (use `policy: RETURN` to allow);
3. outgoing traffic from the Docker bridges returns (`docker_allow_outgoing`, default
   `true`; bridges in `docker_bridges`, default `['docker0', 'br-+']`);
4. everything else is logged and dropped.

A `policy: deny` rule in step 2 still wins over step 3, e.g. to block SMTP from containers.

```
firewall2:
  dockerhost: true
  # docker_allow_outgoing: false  # containers may only answer, not start connections
  rules:
    - comment: Allow HTTPS to Docker
      direction: DOCKER-USER
      dst_port: 443
      policy: RETURN
```

Example variables
------------
```
ipset_files:
  - name: country_nl
    type: "hash:net"
    state: present
    file: "country_nl.netset"

ipset_rules:
  - name: my-ipspace
    type: "hash:net"
    state: present
    addresses:
      - 1.2.3.0/22
      - 2.3.4.5/32

firewall:
  input_policy: "deny"  # Deny incoming traffic & log. Not by policy! DROP = by policy
  output_policy: "ACCEPT"  # allow outgoing traffic by default
  forward_policy: "deny"  # Deny incoming traffic & log. Not by policy! DROP = by policy
  log: true  # Log policy dropped traffic
  rulesv6:
    - comment: "Allow ICMP"
      proto: ipv6-icmp
  rules:
    - comment: "Allow ping"
      proto: icmp
      icmp_type: echo-request
    - comment: "Allow ssh"
      src_ip: "1.2.3.4/32"
      dst_port: 22
    - comment: Allow port 9000-9005 from dutch ip space
      dst_port: 9000:9005
      proto: tcp
      src_set: country_nl
```

Example Playbook
----------------
```
- hosts: all
  roles:
    - firewall
```

License
-------

GPLv2

Author Information
------------------
Cees Moerkerken