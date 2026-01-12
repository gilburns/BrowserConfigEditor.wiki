# Export Formats

BrowserConfigEditor supports four export formats to accommodate different deployment methods. This guide explains each format, when to use it, and how to deploy it.

## Available Export Formats

| Format | File Extension | Primary Use Case |
|--------|----------------|------------------|
| **Property List** | `.plist` | macOS MDM deployment |
| **JSON** | `.json` | Cross-platform, APIs, automation |
| **Intune XML** | `.xml` | Microsoft Intune deployment |
| **Shell Script** | `.sh` | Direct deployment via script |

## Exporting Your Configuration

1. Configure one or more policies
2. Click **"Export..."** button (bottom-right)
3. Choose format from the **Format** dropdown

![Export Dialog](screenshots/export-dialog-format-selector.png)
*Screenshot placeholder: Save panel with format dropdown*

4. Choose save location and filename
5. Click **"Save"**

![Export Success](screenshots/export-success-message.png)
*Screenshot placeholder: Export success dialog*

---

## Property List (.plist)

### Description
XML-based property list file in Apple's standard format for storing configuration data.

### When to Use
- Deploying via macOS MDM solutions (Jamf Pro, Mosyle, Kandji, Intune for macOS, etc.)
- Manual deployment to `/Library/Preferences/`
- Integration with Configuration Profiles

### File Structure
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>BookmarkBarEnabled</key>
    <true/>
    <key>HomepageLocation</key>
    <string>https://www.example.com</string>
    <key>RestoreOnStartupURLs</key>
    <array>
        <string>https://www.example.com</string>
        <string>https://mail.example.com</string>
    </array>
</dict>
</plist>
```

### MDM Deployment Steps

For detailed step-by-step instructions for your MDM platform, see **[MDM Deployment Guide](MDM-Deployment)**.

**Quick overview**:

#### Jamf Pro
1. Navigate to **Computers** → **Configuration Profiles** → **+ New**
2. Add **Application & Custom Settings** payload
3. Upload your `.plist` file
4. Set **Preference Domain** to browser's bundle ID (e.g., `com.google.Chrome`)
5. Scope to target computers and save

📚 [Detailed Jamf Instructions](MDM-Deployment#jamf-pro)

#### Microsoft Intune
1. Use **Intune XML (.xml)** export format instead of plist
2. Create **Preference File** configuration profile
3. Upload XML file with preference domain
4. Assign to device groups

📚 [Detailed Intune Instructions](MDM-Deployment#microsoft-intune)

#### Other MDM Platforms
Most MDMs follow a similar process. See the **[MDM Deployment Guide](MDM-Deployment)** for:
- Mosyle
- Kandji
- Addigy
- SimpleMDM
- Generic instructions for other platforms

#### Manual Deployment
Copy the file to:
```bash
sudo cp com.google.Chrome.plist /Library/Preferences/
sudo chmod 644 /Library/Preferences/com.google.Chrome.plist
sudo chown root:wheel /Library/Preferences/com.google.Chrome.plist
```

### Validation
Validate plist syntax:
```bash
plutil -lint com.google.Chrome.plist
```

---

## JSON (.json)

### Description
Platform-independent JavaScript Object Notation format with pretty printing and sorted keys.

### When to Use
- Cross-platform policy management (Windows Group Policy, Linux)
- API integrations
- Version control (Git-friendly format)
- Automation scripts
- Documentation

### File Structure
```json
{
  "BookmarkBarEnabled": true,
  "HomepageLocation": "https://www.example.com",
  "RestoreOnStartupURLs": [
    "https://www.example.com",
    "https://mail.example.com"
  ]
}
```

### Use Cases

#### Windows Group Policy
Convert JSON to Windows registry format or use with policy management tools that accept JSON input.

#### Configuration Management Tools
Import into Ansible, Puppet, Chef, or similar tools:
```yaml
# Ansible example
- name: Configure Chrome policies
  copy:
    content: "{{ lookup('file', 'chrome-policies.json') | from_json }}"
    dest: /etc/opt/chrome/policies/managed/policies.json
```

#### API Integration
POST JSON directly to policy management APIs or configuration services.

#### Version Control
JSON is human-readable and Git-friendly for tracking policy changes over time.

### Validation
Validate JSON syntax:
```bash
python3 -m json.tool com.google.Chrome.json
```

---

## Intune XML (.xml)

### Description
XML file containing only key-value pairs (plist format without headers/wrapper), specifically formatted for Microsoft Intune Preference Templates.

### When to Use
- Deploying browser policies via Microsoft Intune to macOS devices
- Required format for Intune's macOS Custom Configuration profiles using Preference Files

### File Structure
```xml
<key>BookmarkBarEnabled</key>
<true/>
<key>HomepageLocation</key>
<string>https://www.example.com</string>
<key>RestoreOnStartupURLs</key>
<array>
    <string>https://www.example.com</string>
    <string>https://mail.example.com</string>
</array>
```

**Note**: This format has **no** XML header, DOCTYPE, or `<plist>` wrapper—just the dictionary contents.

### Microsoft Intune Deployment

For complete step-by-step Intune deployment instructions, see **[MDM Deployment Guide - Microsoft Intune](MDM-Deployment#microsoft-intune)**.

**Quick summary**:
1. Export as **Intune XML (.xml)** format
2. Create **Preference File** configuration profile in Endpoint Manager
3. Upload XML file with preference domain
4. Assign to device groups and deploy

### Important Notes
- The XML file contains **only the key-value pairs**, not a complete plist
- Intune wraps these pairs in a proper plist structure during deployment
- The preference domain **must** match the browser's bundle identifier

📚 **[Detailed Intune Deployment Guide](MDM-Deployment#microsoft-intune)**

---

## Shell Script (.sh)

### Description
Executable zsh/bash script that writes the complete plist file to `/Library/Preferences/`. Includes root permission checks and file ownership management.

### When to Use
- Direct deployment on target machines
- Imaging workflows
- Remote script execution
- Automated provisioning
- Quick testing without MDM

### File Structure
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
# Usage: sudo ./com.google.Chrome.sh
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
</dict>
</plist>
PLIST_EOF

# Set proper permissions (readable by all, writable by root)
chmod 644 "$PLIST_PATH"
chown root:wheel "$PLIST_PATH"

echo "Successfully wrote configuration to $PLIST_PATH"
echo "Configuration contains 1 policy setting(s)"
```

### Deployment Methods

#### Local Execution
```bash
# Make executable (already done by BrowserConfigEditor)
chmod +x com.google.Chrome.sh

# Run with sudo
sudo ./com.google.Chrome.sh
```

#### Remote Execution (SSH)
```bash
# Copy to remote machine
scp com.google.Chrome.sh admin@target-mac:/tmp/

# Execute remotely
ssh admin@target-mac "sudo /tmp/com.google.Chrome.sh"
```

#### ARD / Apple Remote Desktop
1. Copy script to target machines
2. Use Send UNIX Command:
   ```bash
   sudo /path/to/com.google.Chrome.sh
   ```

#### MDM Script Deployment
Upload the script to your MDM and deploy as a policy script or run command.

### Script Features

✅ **Root Check**: Refuses to run without sudo
✅ **Automatic Permissions**: Sets correct file permissions (644, root:wheel)
✅ **Error Handling**: Validates successful write
✅ **Documentation**: Includes domain, date, and usage instructions
✅ **Executable**: Pre-configured with execute permissions

### When to Use Scripts vs. MDM

**Use Scripts When**:
- Quick testing or proof-of-concept
- Imaging or provisioning workflows
- No MDM available
- Temporary deployments

**Use MDM When**:
- Ongoing policy management needed
- Policies may change over time
- Centralized visibility required
- Compliance reporting needed

### Testing Script Deployment

After running the script:

1. Verify the file exists:
   ```bash
   ls -l /Library/Preferences/com.google.Chrome.plist
   ```

2. Check permissions:
   ```bash
   -rw-r--r--  1 root  wheel  1234 Jan 11 14:30 /Library/Preferences/com.google.Chrome.plist
   ```

3. Validate plist:
   ```bash
   plutil -lint /Library/Preferences/com.google.Chrome.plist
   ```

4. View policies:
   ```bash
   defaults read /Library/Preferences/com.google.Chrome
   ```

5. Launch browser and verify policies are applied

---

## Choosing the Right Format

Use this decision tree:

```
Do you have an MDM solution?
├─ Yes → Is it Microsoft Intune?
│  ├─ Yes → Use Intune XML (.xml)
│  └─ No → Use Property List (.plist)
└─ No → Do you need cross-platform compatibility?
   ├─ Yes → Use JSON (.json)
   └─ No → Use Shell Script (.sh) for direct deployment
```

## Format Comparison

| Feature | plist | JSON | Intune XML | Shell Script |
|---------|-------|------|------------|--------------|
| **MDM Deployment** | ✅ | ⚠️ | ✅ | ⚠️ |
| **Cross-Platform** | ❌ | ✅ | ❌ | ❌ |
| **Direct Deployment** | ⚠️ | ❌ | ❌ | ✅ |
| **Version Control** | ⚠️ | ✅ | ⚠️ | ✅ |
| **Validation Tools** | ✅ | ✅ | ⚠️ | ✅ |
| **Human Readable** | ⚠️ | ✅ | ⚠️ | ✅ |
| **Auto-Deploy** | ❌ | ❌ | ❌ | ✅ |

✅ = Excellent
⚠️ = Possible but requires conversion
❌ = Not recommended

## Best Practices

1. **Test First**: Always test exports on a non-production system
2. **Backup**: Keep copies of exported configurations
3. **Version Control**: Store JSON or script files in Git for tracking changes
4. **Documentation**: Include comments about what policies do and why they're set
5. **Consistent Naming**: Use the domain name in filenames (e.g., `com.google.Chrome.plist`)

## Next Steps

After exporting, deploy your configuration:

### MDM Deployment (Recommended)
📚 **[MDM Deployment Guide](MDM-Deployment)** - Complete step-by-step guides for:
- Jamf Pro
- Microsoft Intune
- Mosyle
- Kandji
- Addigy
- SimpleMDM
- Other MDM platforms

### Alternative Deployment Methods
- **[Shell Script Deployment](Shell-Script-Deployment)** - Detailed guide to script deployment
- **[Importing Configurations](Importing-Configurations)** - Re-import to edit configurations later

---

**Need Help?** See [Troubleshooting](Troubleshooting) for export issues or [MDM Deployment Guide](MDM-Deployment) for deployment help.
