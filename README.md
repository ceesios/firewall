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
Ubuntu (rules in `/etc/iptables/rules.v4|v6`, iptables-persistent) and RHEL/Rocky 9
(rules in `/etc/sysconfig/iptables|ip6tables`, iptables-services). On RedHat firewalld is
stopped, disabled and masked, and ipsets are loaded by `ipset-service` before iptables.

IPv6
----
- `firewall_enable_ipv6` (default `false`): enable IPv6 and load `rulesv6`. When false,
  IPv6 is disabled with sysctl.
- `firewall_ipv6_keep_lo` (default `false`): with IPv6 disabled, keep it on `lo`, so `::1`
  works (needed by e.g. FreeIPA).

Drift check
-----------
On every run the running filter table is compared with the saved rules; when they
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
    - comment: "Allow ICMP"
      proto: icmp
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