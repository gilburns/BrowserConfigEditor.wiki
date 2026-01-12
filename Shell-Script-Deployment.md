# Shell Script Deployment

This guide covers deploying browser policies using the shell script export format. Shell scripts provide a quick way to deploy policies without MDM, ideal for testing, imaging workflows, or environments without centralized management.

## Overview

The shell script export creates an executable file that:
- Contains the complete policy configuration as an embedded plist
- Writes the plist to `/Library/Preferences/{domain}.plist`
- Sets proper file permissions (644, root:wheel)
- Checks for root privileges before running
- Provides deployment feedback

## When to Use Shell Scripts

### Good Use Cases

✅ **Testing**: Quick deployment for testing policies before MDM rollout
✅ **Imaging**: Include in Mac imaging workflows
✅ **No MDM**: Environments without MDM solutions
✅ **Remote deployment**: SSH-based deployment to individual Macs
✅ **Temporary policies**: Short-term configurations
✅ **Lab/classroom**: Quick setup for multiple machines

### When Not to Use Shell Scripts

❌ **Ongoing management**: Use MDM for policies that may change
❌ **Large deployments**: MDM provides better scalability and reporting
❌ **Compliance requirements**: MDM offers audit trails and enforcement
❌ **Remote management**: MDM provides centralized control

For production deployments, see **[MDM Deployment Guide](MDM-Deployment)**.

---

## Creating a Shell Script

### Export Process

1. **Configure policies** in BrowserConfigEditor
2. Click **Export...**
3. Select **Shell Script (.sh)** format
4. Choose save location
5. Enter filename (e.g., `deploy-chrome-policies.sh`)
6. Click **Save**

![Export Shell Script](screenshots/export-shell-script.png)
*Screenshot placeholder: Exporting as shell script*

### What Gets Created

The exported script contains:

```bash
#!/bin/zsh
#
# Browser Policy Configuration Script
# Domain: com.google.Chrome
# Generated: Jan 11, 2026 at 2:30 PM
#
# This script writes browser policy configuration to:
#     /Library/Preferences/com.google.Chrome.plist
#
# Usage: sudo ./deploy-chrome-policies.sh
#

# Check if running as root
if [ "$EUID" -ne 0 ]; then
    echo "Error: This script must be run with sudo (root privileges)"
    echo "Usage: sudo $0"
    exit 1
fi

# Define target path
PLIST_PATH="/Library/Preferences/com.google.Chrome.plist"

# Create plist content
cat > "$PLIST_PATH" <<'PLIST_EOF'
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>HomepageLocation</key>
    <string>https://www.example.com</string>
    <!-- Additional policies here -->
</dict>
</plist>
PLIST_EOF

# Set proper permissions
chmod 644 "$PLIST_PATH"
chown root:wheel "$PLIST_PATH"

echo "Successfully wrote configuration to $PLIST_PATH"
echo "Configuration contains 5 policy setting(s)"
```

### Script Features

✅ **Automatic permissions**: Script is created with execute bit set
✅ **Root check**: Refuses to run without sudo
✅ **Embedded plist**: Complete configuration in one file
✅ **Proper ownership**: Sets root:wheel ownership
✅ **Feedback**: Reports success and policy count
✅ **Self-documenting**: Includes domain, date, and usage instructions

---

## Deploying Shell Scripts

### Local Execution

On the target Mac:

```bash
# Navigate to script location
cd ~/Downloads

# Run with sudo (required)
sudo ./deploy-chrome-policies.sh
```

**Output**:
```
Successfully wrote configuration to /Library/Preferences/com.google.Chrome.plist
Configuration contains 5 policy setting(s)
```

### Remote Deployment via SSH

Deploy to multiple Macs remotely:

```bash
# Copy script to remote Mac
scp deploy-chrome-policies.sh admin@mac1.example.com:/tmp/

# Execute remotely
ssh admin@mac1.example.com "sudo /tmp/deploy-chrome-policies.sh"

# Deploy to multiple Macs
for mac in mac1 mac2 mac3; do
    scp deploy-chrome-policies.sh admin@${mac}.example.com:/tmp/
    ssh admin@${mac}.example.com "sudo /tmp/deploy-chrome-policies.sh"
done
```

### Apple Remote Desktop (ARD)

1. Copy script to target Macs using ARD's **Copy Items** feature
2. Use **Send UNIX Command**:
   ```bash
   sudo /path/to/deploy-chrome-policies.sh
   ```

### Jamf Pro Script Deployment

Even if you have Jamf, scripts can be useful for testing:

1. Upload script to Jamf Pro → **Settings** → **Computer Management** → **Scripts**
2. Create policy to run script
3. Scope to test computers
4. Script runs with root privileges automatically

**Note**: For production, use Jamf's Configuration Profiles instead. See **[MDM Deployment Guide](MDM-Deployment#jamf-pro)**.

### Munki Integration

Include in Munki pkginfo:

```xml
<key>installcheck_script</key>
<string>#!/bin/bash
if [ ! -f /Library/Preferences/com.google.Chrome.plist ]; then
    exit 0
fi
exit 1
</string>
<key>postinstall_script</key>
<string>#!/bin/bash
/path/to/deploy-chrome-policies.sh
</string>
```

### Outset Integration

Place script in Outset directory for automatic execution:

```bash
# Run once at boot (requires root)
sudo cp deploy-chrome-policies.sh /usr/local/outset/boot-once/

# Run at every boot
sudo cp deploy-chrome-policies.sh /usr/local/outset/boot-every/

# Run once at login
sudo cp deploy-chrome-policies.sh /usr/local/outset/login-once/
```

---

## Verification

After running the script, verify deployment:

### 1. Check File Exists

```bash
ls -la /Library/Preferences/com.google.Chrome.plist
```

**Expected output**:
```
-rw-r--r--  1 root  wheel  1234 Jan 11 14:30 /Library/Preferences/com.google.Chrome.plist
```

Verify:
- ✅ Permissions: `rw-r--r--` (644)
- ✅ Owner: `root`
- ✅ Group: `wheel`

### 2. Validate Plist Syntax

```bash
plutil -lint /Library/Preferences/com.google.Chrome.plist
```

**Expected output**:
```
/Library/Preferences/com.google.Chrome.plist: OK
```

### 3. View Configured Policies

```bash
defaults read /Library/Preferences/com.google.Chrome
```

**Example output**:
```
{
    BookmarkBarEnabled = 1;
    HomepageLocation = "https://www.example.com";
    RestoreOnStartupURLs =     (
        "https://www.example.com",
        "https://mail.example.com"
    );
}
```

### 4. Check Specific Policy

```bash
defaults read /Library/Preferences/com.google.Chrome HomepageLocation
```

**Output**: `https://www.example.com`

### 5. Test in Browser

1. **Completely quit** the browser (⌘+Q)
2. **Relaunch** the browser
3. Navigate to policy page:
   - Chrome: `chrome://policy`
   - Edge: `edge://policy`
4. Verify policies show **Status: OK**
5. Check values match your configuration

![Chrome Policy Page](screenshots/chrome-policy-verification.png)
*Screenshot placeholder: chrome://policy showing deployed policies*

---

## Updating Policies

To update deployed policies:

1. **Import** current configuration into BrowserConfigEditor (or start fresh)
2. **Modify** policies as needed
3. **Export** new shell script
4. **Deploy** updated script to target Macs
5. Users **restart browser** to apply changes

**Note**: Script overwrites existing plist file completely. All policies must be in each script.

---

## Removing Policies

To remove all deployed policies:

```bash
# Remove the plist file
sudo rm /Library/Preferences/com.google.Chrome.plist

# Or remove specific policy
sudo defaults delete /Library/Preferences/com.google.Chrome PolicyName
```

Users must restart browser for changes to take effect.

---

## Advanced Usage

### Custom Script Modifications

You can edit the exported script to customize behavior:

#### Change Target Path

```bash
# Change from system-wide to user-specific
PLIST_PATH="$HOME/Library/Preferences/com.google.Chrome.plist"
```

#### Add Logging

```bash
# Add logging
LOG_FILE="/var/log/browser-policy-deployment.log"
echo "$(date): Deployed Chrome policies" >> "$LOG_FILE"
```

#### Backup Existing Plist

```bash
# Backup before overwriting
if [ -f "$PLIST_PATH" ]; then
    cp "$PLIST_PATH" "${PLIST_PATH}.backup.$(date +%Y%m%d-%H%M%S)"
fi
```

#### Notification to User

```bash
# Notify logged-in user
CURRENT_USER=$(stat -f%Su /dev/console)
sudo -u "$CURRENT_USER" osascript -e 'display notification "Browser policies have been updated. Please restart your browser." with title "IT Notification"'
```

### Packaging Scripts

Create a macOS package for easier distribution:

```bash
# Create package structure
mkdir -p chrome-policies-pkg/scripts

# Copy script to postinstall
cp deploy-chrome-policies.sh chrome-policies-pkg/scripts/postinstall
chmod +x chrome-policies-pkg/scripts/postinstall

# Build package
pkgbuild --identifier com.example.chrome-policies \
         --version 1.0 \
         --scripts chrome-policies-pkg/scripts \
         --nopayload \
         chrome-policies.pkg
```

Deploy the package via:
- Jamf Pro
- Munki
- Manual installation
- macOS Installer

---

## Troubleshooting

### "Permission denied" Error

**Problem**: Can't execute script

**Solutions**:
```bash
# Make executable
chmod +x deploy-chrome-policies.sh

# Or run with explicit interpreter
sudo zsh deploy-chrome-policies.sh
```

### "Must be run with sudo" Error

**Problem**: Script requires root privileges

**Solution**: Always run with `sudo`:
```bash
sudo ./deploy-chrome-policies.sh
```

### Policies Not Applying

**Problem**: Script runs successfully but browser doesn't show policies

**Checklist**:
1. ✅ Verify plist file exists: `ls /Library/Preferences/com.google.Chrome.plist`
2. ✅ Check permissions: `ls -l /Library/Preferences/com.google.Chrome.plist`
3. ✅ Validate syntax: `plutil -lint /Library/Preferences/com.google.Chrome.plist`
4. ✅ Restart browser completely (⌘+Q, not just close windows)
5. ✅ Check `chrome://policy` for errors

### Script Corrupts Existing Plist

**Problem**: Running script breaks existing policies

**Cause**: Script completely replaces plist file

**Solution**: Export current configuration first or modify script to merge policies instead of replace

### Wrong Domain

**Problem**: Script creates plist for wrong browser

**Solution**: Edit script and change `PLIST_PATH` variable:
```bash
# Change from Chrome to Edge
PLIST_PATH="/Library/Preferences/com.microsoft.edgemac.plist"
```

---

## Security Considerations

### Script Integrity

- **Review scripts** before executing
- **Verify source**: Only run scripts you created or trust
- **Check contents**: Review embedded plist for unexpected policies
- **Code signing**: Consider signing scripts for distribution

### Privilege Escalation

- Scripts **require root** to write to `/Library/Preferences/`
- Never remove root check from script
- Use `sudo` explicitly; don't run entire shell as root

### Network Deployment

- Use **secure transfer** methods (scp, SFTP, not FTP)
- **Verify checksums** after transfer:
  ```bash
  shasum -a 256 deploy-chrome-policies.sh
  ```

---

## Comparison: Shell Scripts vs. MDM

| Feature | Shell Script | MDM |
|---------|--------------|-----|
| **Setup Complexity** | Low | Medium-High |
| **Deployment Speed** | Immediate | Next check-in |
| **Centralized Management** | No | Yes |
| **Reporting** | None | Full visibility |
| **Updates** | Re-run script | Update profile |
| **Removal** | Manual | Remove profile |
| **Scale** | Small | Any size |
| **Cost** | Free | MDM license |
| **Audit Trail** | None | Complete |
| **Best For** | Testing, small deployments | Production, enterprise |

**Recommendation**: Use shell scripts for testing and small deployments. For production, use **[MDM deployment](MDM-Deployment)**.

---

## Best Practices

1. **Test first**: Always test on a non-production Mac
2. **Backup**: Back up existing plist before deploying
3. **Document**: Note what policies are deployed and why
4. **Version control**: Store scripts in Git with version tags
5. **Incremental rollout**: Deploy to small groups before organization-wide
6. **User communication**: Notify users before deploying policy changes
7. **Monitor**: Watch for issues after deployment
8. **Transition to MDM**: Plan migration to MDM for production use

---

## Example Workflows

### Quick Test Deployment

```bash
# 1. Export from BrowserConfigEditor as shell script
# 2. Copy to test Mac
scp test-policies.sh admin@testmac.local:/tmp/

# 3. Execute
ssh admin@testmac.local "sudo /tmp/test-policies.sh"

# 4. Verify
ssh admin@testmac.local "defaults read /Library/Preferences/com.google.Chrome"
```

### Lab Deployment

```bash
#!/bin/bash
# Deploy to all lab Macs

SCRIPT="lab-chrome-policies.sh"
MACS=(lab-mac01 lab-mac02 lab-mac03 lab-mac04 lab-mac05)

for mac in "${MACS[@]}"; do
    echo "Deploying to $mac..."
    scp "$SCRIPT" "admin@${mac}.local:/tmp/"
    ssh "admin@${mac}.local" "sudo /tmp/$SCRIPT"
done

echo "Deployment complete!"
```

### Imaging Integration

Add to your imaging workflow (e.g., InstaDMG, AutoDMG successor):

```bash
# Include in imaging script
/path/to/deploy-chrome-policies.sh
/path/to/deploy-edge-policies.sh
/path/to/deploy-firefox-policies.sh
```

---

## Related Pages

- **[MDM Deployment Guide](MDM-Deployment)** - Production deployment with MDM
- **[Export Formats](Export-Formats)** - Understanding all export formats
- **[Troubleshooting](Troubleshooting)** - Fix deployment issues

---

**Ready for production?** Consider transitioning to **[MDM deployment](MDM-Deployment)** for centralized management, reporting, and easier updates.
