# Troubleshooting

Common issues and how to fix them.

## Protocol Services Not Launching

**Symptom:** Nothing happens when you click Launch on SSH/VNC/RDP services.

**Cause 1: Client software not installed**
- SSH needs: PuTTY (Windows), Terminal (Mac/Linux)
- VNC needs: RealVNC, TightVNC, or similar
- RDP needs: Remote Desktop (Windows), Microsoft Remote Desktop (Mac)

Fix: Install the client software you need. See the [Protocol Setup Guide](protocol-handlers.md) for links.

**Cause 2: Protocol not registered**
First time launching, your browser needs permission to open the protocol.

Fix:
1. Click Launch
2. Chrome asks "Open with [App]?"
3. Click "Open"
4. Check "Always open with this app"

**Cause 3: Wrong app opens**
You have multiple clients installed and the OS is using the wrong one.

Fix: Set the default application in your OS settings. See [Protocol Setup Guide](protocol-handlers.md#wrong-app-opens) for instructions.

---

## Custom Images Not Showing

**Symptom:** Uploaded a custom icon for a service but it's not showing.

**Cause 1: Image too large**
Images over 100KB are rejected.

Fix: Use a smaller image or let the extension compress it (should happen automatically).

**Cause 2: Wrong file type**
Only PNG, JPG, and GIF are supported.

Fix: Convert your image to one of these formats.

**Cause 3: Upload didn't complete**
The upload might have failed silently.

Fix:
1. Remove the service
2. Add it again
3. Upload the image again

---

## CSV Import Failing

**Symptom:** "Validation errors" or "Invalid CSV" when importing.

**Cause 1: Wrong format**
The CSV doesn't match the expected format.

Fix:
1. Download the CSV template from the import modal
2. Use that as a guide
3. Make sure your headers match exactly: `type,name,url_or_host,port,username,section`

**Cause 2: Invalid service types**
The "type" column has values that aren't recognized.

Fix: Use only these types: `web`, `ssh`, `vnc`, `rdp`, `telnet`, `custom`

**Cause 3: Bad IP addresses**
If importing hosts, IP addresses must be valid IPv4.

Fix: Check your IP addresses are formatted correctly (e.g., `192.168.1.100`)

---

## Sections Not Working

**Symptom:** Created sections but services aren't showing up in them.

**Cause 1: Sections disabled**
Sections can be toggled off in Settings.

Fix:
1. Go to Settings tab
2. Look for "Enable Sections"
3. Turn it on

**Cause 2: Services not assigned**
Services need to be assigned to sections.

Fix:
1. Edit a service
2. Look for the "Section" dropdown
3. Pick the section you want

---

## Custom Background Not Applying

**Symptom:** Uploaded a background but it's not showing.

**Cause 1: Wrong background mode selected**
Need to select the right option.

Fix:
1. Go to Settings → Page Background
2. Select "Custom Image (Upload)" or "Custom Image (URL)"
3. Then upload/enter your background

**Cause 2: Image too large**
Backgrounds over 500KB are rejected.

Fix: Use a smaller image. The extension will try to compress it, but if it's still too big, you'll need a smaller file.

---

## Service Monitoring Shows "Down" for Working Services

**Symptom:** Enabled monitoring on a service that's running, but it always shows as down (red status).

**Cause 1: Service requires authentication**
Services with login pages (Proxmox, Home Assistant, Portainer, etc.) redirect to login when accessed without credentials. The monitoring sees this redirect as a "down" status.

Fix: Monitoring works best for public endpoints or APIs that respond without authentication. For authenticated services, the monitoring will be unreliable. Consider disabling monitoring for these services or use an external monitoring tool instead.

**Cause 2: CORS restrictions**
The service blocks cross-origin requests from browser extensions.

Fix: Unfortunately, browser-based monitoring can't bypass CORS. Services that block CORS will always show as down. This is a browser security limitation.

**Cause 3: Service blocks HEAD requests**
Some services don't respond to HEAD requests (which monitoring uses).

Fix: There's no workaround for this. The monitoring feature uses HEAD requests to minimize bandwidth, but some services only respond to GET requests.

**Cause 4: Self-signed certificates**
HTTPS services with self-signed certificates may be rejected by the browser.

Fix: Accept the certificate in your browser first by visiting the service URL manually and accepting the security warning. This should allow monitoring to work.

**Services that work well with monitoring:**
- Simple web apps with no login
- API endpoints that respond without authentication
- Status pages
- Health check endpoints
- Public-facing services

**Services that don't work well:**
- Proxmox, Home Assistant, Portainer (login required)
- Services with strict CORS policies
- VPN-protected services
- Anything requiring authentication headers

**Best practice:** Only enable monitoring for services you can access directly without login. For everything else, monitor at the infrastructure level (ping, port checks) rather than HTTP requests.

---

## Dashboard Not Syncing

**Symptom:** Switch profile in popup but dashboard doesn't update until you refresh.

Fix:
1. Refresh the dashboard page once
2. Auto-sync should work after that
3. This is a known issue that's being worked on

---

## Services Tab Empty

**Symptom:** Services tab shows "No services yet" but you added some.

**Cause: Wrong profile selected**
You're viewing a different profile than you think.

Fix: Check the profile dropdown at the top of the Services tab and select the right profile.

---

## Import Fails

**Symptom:** "Invalid JSON" or "Import failed" error.

**Cause 1: File corrupted**
The JSON file is malformed.

Fix:
1. Open the file in a text editor
2. Check it looks like valid JSON (starts with `{`, has quotes around keys, etc.)
3. Try exporting your current data first to see what a valid export looks like

**Cause 2: Old version**
Exports from old versions might not be compatible.

Fix: Unfortunately you might need to manually recreate your profiles.

---

## Dark Mode Issues

**Symptom:** Text hard to read, colors look wrong in dark mode.

Fix:
1. Go to Settings
2. Toggle dark mode off
3. Toggle it back on
4. If still broken, reload the extension at `chrome://extensions`

---

## Extension Not Loading

**Symptom:** Extension icon is grayed out or nothing happens when you click it.

Fix:
1. Open `chrome://extensions/`
2. Find "EnvShift Dashboard"
3. Toggle it off and back on
4. Click the "Reload" button
5. Try again

---

## Data Lost / Profiles Missing

**Symptom:** Your profiles, services, or hosts disappeared.

**Cause: Chrome storage cleared**
Chrome's extension storage was cleared (intentionally or accidentally).

**Prevention:** Export your configuration regularly!

Fix:
1. If you have an export file: Import it from Settings → Import Data
2. If no backup: You'll have to recreate your profiles

**Going forward:**
1. Go to Settings
2. Click "Export All Data"
3. Save the JSON file somewhere safe
4. Do this monthly or when making major changes

---

## Permission Errors

**Symptom:** "Cannot access host" or permission errors in console.

Fix:
1. Open `chrome://extensions/`
2. Find the extension
3. Click "Details"
4. Scroll to "Permissions"
5. Make sure "Site access" is set to "On all sites" (or at least your specific domains)

---

## Drag and Drop Not Working

**Symptom:** Can't reorder services or sections by dragging.

**Cause: Browser blocking it**
Sometimes Chrome's security prevents drag-drop in development mode.

Fix:
1. Reload the extension at `chrome://extensions/`
2. Refresh the page
3. Try again

---

## Still Having Issues?

Before asking for help:
1. Check you're on the latest version
2. Try reloading the extension at `chrome://extensions/`
3. Check the browser console for errors (F12 → Console tab)

Get help:
- Open an issue on [GitHub](https://github.com/envshiftlabs/envshift-dashboard/issues)
- Email: support@envshiftlabs.com

When reporting bugs, include:
- Chrome version (check at `chrome://version`)
- Operating system
- What you were trying to do
- What happened instead
- Steps to reproduce
- Screenshots if relevant
- Any console errors