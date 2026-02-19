# Configuration Examples

Real setups from actual homelabs and development environments.

## Basic Homelab

Three services, one profile. Good starting point if you're running a simple setup.

**Profile: Home Lab**
- Color: Blue (#3b82f6)

**Services:**
```
Proxmox Web UI
- Type: Web (HTTPS)
- URL: https://proxmox.local:8006

Proxmox SSH
- Type: SSH
- Host: 192.168.1.100
- Port: 22
- Username: root

TrueNAS
- Type: Web (HTTPS)
- URL: https://truenas.local

Pi-hole
- Type: Web (HTTP)
- URL: http://pihole.local/admin
```

**Host Mappings:**
```
proxmox.local → 192.168.1.100:8006
truenas.local → 192.168.1.50
pihole.local → 192.168.1.2
```

Works well for quick access to core services. Keep monitoring disabled for Proxmox/TrueNAS since they require login.

---

## Development Environment

Typical web dev setup with multiple local services and tunnels.

**Profile: Local Dev**
- Color: Green (#10b981)

**Sections:**
- Development Servers
- Databases
- Tools

**Services - Development Servers:**
```
Frontend Dev Server
- Type: Web (HTTP)
- URL: http://localhost:3000

Backend API
- Type: Web (HTTP)
- URL: http://localhost:8000

Storybook
- Type: Web (HTTP)
- URL: http://localhost:6006
```

**Services - Databases:**
```
PostgreSQL Admin
- Type: Web (HTTP)
- URL: http://localhost:5050

Redis Commander
- Type: Web (HTTP)
- URL: http://localhost:8081
```

**Services - Tools:**
```
Open Project Folder
- Type: Custom
- Protocol: vscode://file/C:/Projects/myapp

VS Code Remote SSH
- Type: SSH
- Host: dev-server.local
- Username: developer
```

This setup uses sections to keep services organized. The VS Code custom protocol opens your project directly.

---

## Multi-Network Setup

Different profiles for different networks. Switch profiles when you switch context.

**Profile: Home Network**
- 192.168.1.x services
- Local development
- Personal homelab

**Profile: Work VPN**
- 10.0.x.x services
- Company internal tools
- SSH to work servers

**Profile: Client Site**
- 172.16.x.x services
- Client infrastructure
- Temporary services

Each profile has the same logical services (monitoring, databases, etc.) but pointing to different networks. Makes it easy to work across multiple environments without mixing them up.

---

## SSH Bastion Pattern

Common security pattern where you SSH to a bastion host, then from there to internal servers.

**Services:**
```
Bastion Host
- Type: SSH
- Host: bastion.company.com
- Port: 22
- Username: myuser

Internal Server 1 (via Bastion)
- Type: Custom
- Protocol: ssh://myuser@bastion.company.com:22
- Notes: Then SSH to 10.0.1.50

Internal Server 2 (via Bastion)
- Type: Custom
- Protocol: ssh://myuser@bastion.company.com:22
- Notes: Then SSH to 10.0.1.51
```

Use service notes to remember the internal IPs. Launch the bastion service, then SSH from there to internal hosts. Not automatic, but keeps everything organized.

---

## Media Server Setup

All your media services in one place.

**Profile: Media Center**
- Color: Purple (#a855f7)

**Sections:**
- Streaming
- Downloads
- Management

**Services - Streaming:**
```
Plex
- Type: Web (HTTPS)
- URL: https://plex.local:32400

Jellyfin
- Type: Web (HTTP)
- URL: http://jellyfin.local:8096
```

**Services - Downloads:**
```
Sonarr
- Type: Web (HTTP)
- URL: http://sonarr.local:8989

Radarr
- Type: Web (HTTP)
- URL: http://radarr.local:7878

qBittorrent
- Type: Web (HTTP)
- URL: http://nas.local:8080
```

**Services - Management:**
```
NAS File Browser
- Type: Web (HTTPS)
- URL: https://nas.local

NAS SSH
- Type: SSH
- Host: 192.168.1.50
- Username: admin
```

Monitoring works well here since most of these services respond without authentication.

---

## Quick Launch Groups

Morning routine: start everything you need with one click.

**Group: Dev Stack**
- Frontend Dev Server
- Backend API
- PostgreSQL Admin
(Launches all three services)

**Group: Homelab Check**
- Proxmox Web UI
- TrueNAS
- Pi-hole
(Opens all management interfaces)

Launch groups save time when you have a regular workflow. Free tier supports unlimited groups with up to 5 services each.

---

## Protocol Handler Workflows

**Remote Desktop Management:**
```
Windows Server 1
- Type: RDP
- Host: 192.168.1.200

Windows Server 2
- Type: RDP
- Host: 192.168.1.201

Backup Server
- Type: RDP
- Host: 192.168.1.202
```

Click, connect, done. No digging through Remote Desktop Connection settings.

**Development Tools:**
```
Open Slack Workspace
- Type: Custom
- Protocol: slack://open?team=TEAMID

Daily Standup Notes
- Type: Custom
- Protocol: obsidian://open?vault=Work&file=Standup

Launch Steam Game
- Type: Custom
- Protocol: steam://rungameid/1245620
```

Custom protocols integrate your daily tools directly into the dashboard.

---

## Network Equipment

Router, switches, and other infrastructure devices.

**Profile: Network Gear**
- Color: Orange (#f97316)

**Services:**
```
OPNsense Firewall
- Type: Web (HTTPS)
- URL: https://firewall.local

OPNsense SSH
- Type: SSH
- Host: 192.168.1.1
- Username: root

UniFi Controller
- Type: Web (HTTPS)
- URL: https://unifi.local:8443

Switch 1 Management
- Type: Web (HTTPS)
- URL: https://192.168.1.10

Switch 2 Management
- Type: Telnet
- Host: 192.168.1.11
- Port: 23
```

Telnet for older switches that don't have web interfaces. SSH for everything else.

---

## Monitoring Dashboard

If you run monitoring tools, keep them separate from production services.

**Profile: Monitoring**
- Color: Red (#ef4444)

**Services:**
```
Grafana
- Type: Web (HTTP)
- URL: http://grafana.local:3000
- Monitoring: Enabled

Prometheus
- Type: Web (HTTP)
- URL: http://prometheus.local:9090
- Monitoring: Enabled

Uptime Kuma
- Type: Web (HTTP)
- URL: http://uptime.local:3001
- Monitoring: Enabled
```

These services respond without authentication, so monitoring works well. Keep this profile separate so you can quickly switch to it when investigating issues.

---

## File Server Access

Different ways to access file shares and storage.

**Services:**
```
TrueNAS Web UI
- Type: Web (HTTPS)
- URL: https://truenas.local

Network Share (SMB)
- Type: Custom
- Protocol: file://192.168.1.50/share
- Notes: Opens File Explorer to network share (2 slashes after file:)

Local Project Folder
- Type: Custom
- Protocol: file:///C:/Projects
- Notes: Opens File Explorer to local folder (3 slashes after file:)

SFTP Connection
- Type: SSH
- Host: 192.168.1.50
- Username: admin
- Notes: Use FileZilla or WinSCP after SSH
```

**About file:// protocols:**

Network shares use two slashes because you're specifying a host: `file://[hostname]/[path]`

Local paths use three slashes because there's no hostname (empty authority): `file:///[path]`

Think of it like this:
- `file://` + `192.168.1.50/share` = network location
- `file://` + `/C:/Projects` = local location (extra slash for empty hostname)

---

## Testing Environment

Keep test services separate from production.

**Profile: Staging**
- Color: Yellow (#eab308)
- Same structure as production profile
- Different IPs/ports

Clone your production profile, rename it to "Staging", and update all the IPs. Makes it easy to test changes before pushing to prod.

---

## Tips from Real Usage

**Use service notes for credentials you need to remember:**
- Default username if it's not admin
- Port forwarding rules
- SSH key locations
- Anything you look up repeatedly

**Profile colors matter:**
- Production: Red (so you know you're live)
- Development: Green (safe to break things)
- Testing: Yellow (be careful)

**Section naming:**
- Keep it simple: "Web Services", "SSH Servers", "Databases"
- Avoid being too specific: "Monday Services" doesn't scale
- Use what makes sense to you, not what looks organized

**Host mappings vs services:**
- Add host mappings for things you type in the browser
- Add services for things you click
- Some things need both (Proxmox gets a host mapping so the URL works, and a service for quick access)

**Monitoring best practices:**
- Only enable it for services without login pages
- Set check intervals based on importance (critical = 1 min, nice-to-have = 15 min)
- If a service shows "down" but works fine, turn off monitoring for it

**Launch groups:**
- Morning routine (everything you open every day)
- Client work (specific client services)
- Don't make too many groups - you'll forget what's in them