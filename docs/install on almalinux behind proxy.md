# Install WebHost on AlmaLinux Behind a Proxy

Guide for running the Archipelago WebHost on an AlmaLinux VPS that reaches the internet through an outbound HTTP(S) proxy, with the website bound to a **unique non-default port**.

If you only need to play and a release build exists for your platform, prefer the [releases page](https://github.com/ArchipelagoMW/Archipelago/releases). This document is for self-hosting the website and room servers.

Related: [Running From Source](running%20from%20source.md), [Deploy Using Containers](deploy%20using%20containers.md), [WebHost configuration sample](webhost%20configuration%20sample.yaml).


## What you need

* AlmaLinux 8 or 9 (or compatible RHEL clone)
* Root or `sudo` access
* Outbound HTTP proxy URL (and credentials if required), for example `http://proxy.example.com:3128`
* A free TCP port for the website (examples below use `39281`)
* A dedicated TCP range for game/room servers that can be forwarded through the same edge/proxy or firewall path
* Public hostname or IP clients will use (`HOST_ADDRESS`)


## 1. Configure the outbound proxy

Export proxy variables for the current shell (and for services launched from that shell):

```bash
export http_proxy="http://USER:PASSWORD@proxy.example.com:3128"
export https_proxy="http://USER:PASSWORD@proxy.example.com:3128"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
export no_proxy="localhost,127.0.0.1"
export NO_PROXY="$no_proxy"
```

Omit `USER:PASSWORD@` if the proxy does not require authentication.

Persist them for interactive and systemd-friendly use:

```bash
sudo tee /etc/profile.d/proxy.sh >/dev/null <<'EOF'
export http_proxy="http://proxy.example.com:3128"
export https_proxy="http://proxy.example.com:3128"
export HTTP_PROXY="$http_proxy"
export HTTPS_PROXY="$https_proxy"
export no_proxy="localhost,127.0.0.1"
export NO_PROXY="$no_proxy"
EOF
sudo chmod 644 /etc/profile.d/proxy.sh
source /etc/profile.d/proxy.sh
```

Configure DNF so package installs also use the proxy:

```bash
sudo tee -a /etc/dnf/dnf.conf >/dev/null <<'EOF'
proxy=http://proxy.example.com:3128
# proxy_username=
# proxy_password=
EOF
```

Configure Git when cloning through the proxy:

```bash
git config --global http.proxy "$http_proxy"
git config --global https.proxy "$https_proxy"
```


## 2. Install system packages

```bash
sudo dnf -y update
sudo dnf -y install git python3.12 python3.12-pip python3.12-devel \
  gcc gcc-c++ make sqlite firewalld
sudo systemctl enable --now firewalld
```

AlmaLinux 8 may ship Python 3.11 as the newest supported stream. Any Python version accepted by [Running From Source](running%20from%20source.md#general) is fine; adjust package names (`python3.11`, `python3.11-pip`, …) accordingly.


## 3. Get the source and create a venv

```bash
sudo useradd --system --create-home --home-dir /opt/archipelago --shell /sbin/nologin archipelago
sudo mkdir -p /opt/archipelago
sudo chown archipelago:archipelago /opt/archipelago

sudo -u archipelago -H bash -lc '
  source /etc/profile.d/proxy.sh
  cd /opt/archipelago
  git clone https://github.com/ArchipelagoMW/Archipelago.git app
  cd app
  python3.12 -m venv .venv
  source .venv/bin/activate
  python -m pip install --upgrade pip
  python ModuleUpdate.py -y
'
```

Replace the clone URL with your fork if you are deploying a modified tree.


## 4. Configure a unique website port

Copy the sample config and set a non-default port:

```bash
sudo -u archipelago -H bash -lc '
  cd /opt/archipelago/app
  cp docs/webhost\ configuration\ sample.yaml config.yaml
'
```

Edit `/opt/archipelago/app/config.yaml` and set at least:

```yaml
SECRET_KEY: "replace-with-a-long-random-string"
PORT: 39281
HOST_ADDRESS: your.public.hostname.or.ip
# Tight, forwardable room-server range (pick ports your edge allows)
GAME_PORTS: [40000-40100]
SELFHOST: true
SELFLAUNCH: true
SELFGEN: true
```

Notes:

* `PORT` is the website listen port. Choose a free high port that your VPS firewall and any upstream reverse proxy will forward uniquely to this host.
* `HOST_ADDRESS` is encoded into patches for client auto-connect. Use the address players reach from outside, not an internal-only name, unless everyone plays on that network.
* `GAME_PORTS` must also be reachable. When the VPS sits behind another proxy or NAT, reserve a contiguous range and forward those ports to the VPS (TCP). Prefer an explicit range over relying on ephemeral fallbacks.


## 5. Open firewall ports

```bash
WEB_PORT=39281
GAME_PORT_LO=40000
GAME_PORT_HI=40100

sudo firewall-cmd --permanent --add-port=${WEB_PORT}/tcp
sudo firewall-cmd --permanent --add-port=${GAME_PORT_LO}-${GAME_PORT_HI}/tcp
sudo firewall-cmd --reload
```

Also open/forward the same ports on any provider security group, edge firewall, or reverse proxy in front of the VPS.


## 6. Run under systemd

Create `/etc/systemd/system/archipelago-webhost.service`:

```ini
[Unit]
Description=Archipelago WebHost
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=archipelago
Group=archipelago
WorkingDirectory=/opt/archipelago/app
EnvironmentFile=-/etc/profile.d/proxy.sh
Environment=SKIP_REQUIREMENTS_UPDATE=true
ExecStart=/opt/archipelago/app/.venv/bin/python WebHost.py
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now archipelago-webhost
sudo systemctl status archipelago-webhost --no-pager
```

Confirm locally:

```bash
curl -I "http://127.0.0.1:39281/"
```

From outside the VPS (after proxy/firewall forwarding is in place):

```bash
curl -I "http://your.public.hostname.or.ip:39281/"
```


## 7. If an inbound reverse proxy sits in front

When another host terminates TLS or HTTP and forwards to this VPS, keep Archipelago on its unique backend port and only expose that port to the reverse proxy.

Example nginx upstream target on the edge box:

```nginx
location / {
  proxy_pass http://VPS_INTERNAL_IP:39281;
  proxy_set_header Host $host;
  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
  proxy_set_header X-Forwarded-Proto $scheme;
}
```

Room servers still need their own forwarded TCP ports (`GAME_PORTS`). HTTP reverse proxying does not replace those websocket/game ports.


## Optional: container deploy on a unique host port

If you prefer containers, follow [Deploy Using Containers](deploy%20using%20containers.md). On AlmaLinux, install Docker or Podman first, with the same outbound proxy settings:

```bash
# Docker daemon proxy (rootful Docker)
sudo mkdir -p /etc/systemd/system/docker.service.d
sudo tee /etc/systemd/system/docker.service.d/http-proxy.conf >/dev/null <<'EOF'
[Service]
Environment="HTTP_PROXY=http://proxy.example.com:3128"
Environment="HTTPS_PROXY=http://proxy.example.com:3128"
Environment="NO_PROXY=localhost,127.0.0.1"
EOF
sudo systemctl daemon-reload
sudo systemctl restart docker
```

Map the site to a unique host port by changing the nginx publish mapping in `deploy/docker-compose.yml`, for example:

```yaml
ports:
  - "39281:80"
```

The multiworld service still needs host networking (or equivalent broad port publishing) so dynamically allocated room ports remain reachable.


## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `dnf` / `pip` / `git` hang or time out | Proxy env vars or `/etc/dnf/dnf.conf` not set for that process |
| Website works locally, not externally | `firewalld`, cloud security group, or upstream proxy not forwarding `PORT` |
| Website loads, clients cannot join rooms | `GAME_PORTS` not forwarded, or `HOST_ADDRESS` is wrong |
| Bind / permission denied on port 80 | Use a high unique `PORT` (this guide) instead of privileged ports |
| systemd unit ignores proxy | Ensure `EnvironmentFile=-/etc/profile.d/proxy.sh` or explicit `Environment=` lines |

Logs:

```bash
sudo journalctl -u archipelago-webhost -f
```


## Updating

```bash
sudo systemctl stop archipelago-webhost
sudo -u archipelago -H bash -lc '
  source /etc/profile.d/proxy.sh
  cd /opt/archipelago/app
  git pull
  source .venv/bin/activate
  python ModuleUpdate.py -y
'
sudo systemctl start archipelago-webhost
```
