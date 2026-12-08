# Setup notes

Key configuration used to build the honeypot. Replace the admin SSH port with
your own non-standard value.

## 1. VPS / SSH hardening

A non-root admin user with `sudo`, key-only authentication, root login disabled,
and the real SSH moved off port 22 so Cowrie can use it.

`/etc/ssh/sshd_config.d/99-hardening.conf`
```
Port 62222
```

`/etc/ssh/sshd_config.d/99-hardening-auth.conf`
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
```

## 2. Firewall + redirect port 22 to Cowrie

Cowrie listens on 2222 (unprivileged). `ufw` allows the admin port, port 22
(the honeypot), and 2222; a NAT rule redirects inbound 22 to 2222.

ufw rules:
```
ufw default deny incoming
ufw default allow outgoing
ufw allow 62222/tcp    # admin SSH
ufw allow 22/tcp       # honeypot (redirected)
ufw allow 2222/tcp     # Cowrie listener
```

NAT redirect, added at the top of `/etc/ufw/before.rules` (above `*filter`):
```
*nat
:PREROUTING ACCEPT [0:0]
-A PREROUTING -p tcp --dport 22 -j REDIRECT --to-port 2222
COMMIT
```

## 3. Cowrie

Copied `etc/cowrie.cfg.dist` to `etc/cowrie.cfg` and set a believable hostname;
JSON logging (the `jsonlog` output) is enabled by default and is what Filebeat reads.
```
[honeypot]
hostname = srv01
```
Cowrie runs under systemd (see `cowrie.service`).

## 4. Elasticsearch index template

Maps `geoip.location` as a geo_point so the Kibana map renders. Create with:
`curl -X PUT http://127.0.0.1:9200/_index_template/cowrie -H 'Content-Type: application/json' -d @index-template.json`
```json
{
  "index_patterns": ["cowrie-*"],
  "template": {
    "mappings": {
      "properties": {
        "geoip": { "properties": { "location": { "type": "geo_point" } } }
      }
    }
  }
}
```

## Pipeline overview

Internet (port 22) -> ufw -> redirect to Cowrie (2222) -> cowrie.json
-> Filebeat (GeoIP pipeline) -> Elasticsearch (cowrie-*) -> Kibana dashboard

Elasticsearch and Kibana are bound to localhost and reached only over an SSH tunnel:
`ssh -p 62222 -L 5601:127.0.0.1:5601 user@server` then open http://localhost:5601
