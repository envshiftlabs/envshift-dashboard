# Protocol Handlers Guide

Protocol handlers let you launch SSH, VNC, RDP, and other services directly from the extension instead of opening a web page.

## What Are Protocol Handlers?

Instead of opening Chrome, protocol handlers launch the appropriate desktop application:

- `ssh://` - Opens your SSH client (PuTTY, Terminal, etc.)
- `vnc://` - Opens your VNC viewer (RealVNC, TightVNC, etc.)
- `rdp://` - Opens Remote Desktop
- `telnet://` - Opens Telnet client
- Custom protocols work too if you have an app registered for them

## Setup by Service Type

### SSH Services

**What you need:**
- Windows: [PuTTY](https://www.putty.org/), Windows Terminal, or OpenSSH
- Mac: Built-in Terminal (already works)
- Linux: Built-in Terminal (already works)

**Adding an SSH service:**
```
Type: SSH
Name: Proxmox SSH
Host: 192.168.1.100
Port: 22 (leave blank for default)
Username: root (optional but saves typing)
```

This creates: `ssh://root@192.168.1.100:22`

**First-time setup on Windows:**
1. Install PuTTY or Windows Terminal
2. Click Launch on an SSH service
3. Chrome asks "Open with PuTTY?"
4. Click "Open" and check "Always open with this app"
5. Done - future launches open automatically

---

### VNC Services

**What you need:**
- Windows: [RealVNC](https://www.realvnc.com/), [TightVNC](https://www.tightvnc.com/), or UltraVNC
- Mac: Built-in Screen Sharing (already works)
- Linux: Remmina, Vinagre, or your distro's built-in viewer

**Adding a VNC service:**
```
Type: VNC
Name: TrueNAS Console
Host: 192.168.1.50
Port: 5900 (leave blank for default)
```

This creates: `vnc://192.168.1.50:5900`

---

### RDP Services

**What you need:**
- Windows: Built-in Remote Desktop Connection (already works)
- Mac: [Microsoft Remote Desktop](https://apps.apple.com/app/microsoft-remote-desktop/id1295203466)
- Linux: Remmina or Vinagre

**Adding an RDP service:**
```
Type: RDP
Name: Windows Server
Host: 192.168.1.200
Port: (leave blank for default 3389)
```

This creates: `rdp://192.168.1.200`

---

### Telnet Services

**What you need:**
- Most systems have telnet built-in
- Windows: Enable via "Turn Windows features on or off"

**Adding a Telnet service:**
```
Type: Telnet
Name: Network Switch
Host: 192.168.1.1
Port: 23 (leave blank for default)
```

---

### Custom Protocols

The extension supports any protocol your system recognizes. This includes both technical tools and everyday applications.

#### Common Examples

**Development Tools:**
- VS Code: `vscode://file/path/to/project`
- Slack: `slack://channel?team=TEAM&id=CHANNEL`
- Discord: `discord://channel/SERVER/CHANNEL`

**Applications:**
- Steam games: `steam://rungameid/GAMEID`
- Spotify: `spotify:track:TRACKID` or `spotify:playlist:PLAYLISTID`
- Zoom: `zoommtg://zoom.us/join?confno=MEETING_ID`

**Adding a custom protocol service:**
```
Type: Custom
Name: Steam - Elden Ring
Protocol: steam://rungameid/1245620
```

Or for something simpler:
```
Type: Custom
Name: Spotify Playlist
Protocol: spotify:playlist:37i9dQZF1DXcBWIGoYBM5M
```

#### Finding Protocol URLs

Most applications document their protocol handlers:
- Check the app's documentation or support site
- Search for "[App Name] protocol handler" or "[App Name] URI scheme"
- Many apps show protocol links when you share or export

**Examples of where to find them:**
- **Steam:** Right-click game in library → Properties → Look for App ID
- **Spotify:** Share button → Copy link → Replace `https://open.spotify.com` with `spotify:`
- **Discord:** Copy channel link, replace `https://discord.com/channels/` with `discord://channel/`

#### More Protocol Examples

**Development Environments:**
- VS Code Remote: `vscode-remote://ssh-remote+hostname/path/to/folder`
- VS Code File: `vscode://file/C:/Projects/myapp` (Windows) or `vscode://file//home/user/project` (Linux/Mac)
- Obsidian: `obsidian://open?vault=VaultName&file=FileName`
- Sublime: `sublime://open?url=file:///path/to/file`

**File System:**
- Network Share: `file://192.168.1.50/share`
- Windows UNC: `\\192.168.1.50\share`
- Local Folder (Windows): `file:///C:/Projects`
- Local Folder (Linux/Mac): `file:///home/user/projects`

**Communication:**
- Slack Channel: `slack://channel?team=TEAMID&id=CHANNELID`
- Teams Meeting: `msteams://teams.microsoft.com/l/meetup-join/...`
- Zoom Meeting: `zoommtg://zoom.us/join?confno=MEETINGID`

**Media:**
- VLC: `vlc://path/to/media/file.mp4`
- iTunes: `itmss://music.apple.com/...` or `itms://...`

**Understanding file:// Slashes:**

The number of slashes depends on whether you're accessing a network location or local path.

**Network shares (2 slashes):**
```
file://192.168.1.50/share
file://nas.local/documents
```
Format: `file://[hostname]/[path]`

**Local paths (3 slashes):**
```
file:///C:/Projects
file:///home/user/documents
```
Format: `file:///[path]` (the third slash represents an empty hostname)

The extra slash in local paths exists because the URI format is `scheme://authority/path`. Network locations have an authority (the hostname), local paths don't (empty authority = extra slash).

**Windows UNC paths:**
Windows also understands UNC format directly: `\\192.168.1.50\share`
This format only works for network shares, not local paths.

#### Important Note About Custom Protocols

**Registry Modifications (Windows Users):**

Some applications require registering custom protocol handlers in the Windows Registry before they work. While this is possible and commonly done, we need to be clear about the risks:

Please be aware that modifying the Windows Registry can affect system stability if done incorrectly. If you choose to add custom protocol handlers to your registry:
- Make sure you understand what changes you're making
- Create a registry backup before making any modifications
- Follow official documentation from the application developer
- Test thoroughly in a non-critical environment first

We provide this extension as a tool to work with existing protocol handlers on your system. Any modifications you make to system settings or the registry are done at your own discretion and risk. If you're unsure about registry modifications, it's best to stick with protocols that your applications already support out of the box, or consult with someone experienced in system administration.

**Mac/Linux users:** Protocol handlers are typically managed through your system's default applications settings, which is generally safer than Windows Registry modifications.

---

## Troubleshooting

### Nothing happens when I click Launch

This usually means:
1. You don't have the client software installed
2. Or it's not registered as the default handler for that protocol

**Fix:**
1. Install the appropriate client (see "What you need" above)
2. Try launching again
3. Chrome will ask "Open with [App]?"
4. Click "Open" and check "Always open with this app"

### Wrong app opens

If the wrong application opens when you launch a service:

**Windows:**
1. Settings → Apps → Default apps
2. Choose default applications by protocol
3. Set your preferred SSH/VNC/RDP app

**Mac:**
1. Find any file or link that opens with the protocol
2. Right-click → Get Info
3. Open with → [Your preferred app]
4. Click "Change All..."

**Linux:**
1. System Settings → Default Applications
2. Set preferred applications for each protocol

### Port not connecting

Make sure:
- The port is correct
- The service is actually running on that port
- Your firewall allows the connection
- You're on the right network (VPN, local network, etc.)

---

## Tips

### Saving time with SSH usernames

If you always use the same username (like `root` or `admin`), add it to the service definition. This way you don't have to type it every time you connect.

### Custom ports

The extension uses standard default ports:
- SSH: 22
- VNC: 5900
- RDP: 3389
- Telnet: 23

If your service uses a different port, just enter it in the Port field. Leave it blank to use the default.

### Organizing with sections

If you have a lot of protocol services, group them into sections:
- SSH Servers
- Remote Desktops
- Management Consoles

Makes it easier to find what you need.

### Multiple profiles for different networks

Create profiles for different contexts:
- Home Lab (192.168.1.x)
- Work VPN (10.0.x.x)
- Client Site (172.16.x.x)

Switch profiles when you switch networks.

---

## Security Note

The extension stores:
- Service name
- Host/IP address
- Port number
- Username (if you provide it)

The extension never stores:
- Passwords
- SSH keys
- Any credentials

All authentication happens in your SSH/VNC/RDP client, not in the extension. The extension just launches the client - it doesn't handle the connection itself.

---

## Still Having Issues?

If something's not working:
- Check the [Troubleshooting Guide](troubleshooting.md)
- Open an issue on [GitHub](https://github.com/envshiftlabs/envshift-dashboard/issues)
- Include your OS, client software, and what happens when you click Launch