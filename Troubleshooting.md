# Troubleshooting

This guide covers common issues you may encounter when using BrowserConfigEditor and their solutions.

## Browser Selection Issues

### Browser Not Appearing in Selection Dialog

**Symptoms**: Expected browser doesn't show in the browser selection list.

**Possible Causes**:
- Browser not installed
- Browser installed in non-standard location
- Browser not recognized by BrowserConfigEditor
- Browser doesn't include a policy manifest

**Solutions**:

1. **Verify Installation**:
   ```bash
   ls /Applications/ | grep -i chrome
   ls /Applications/ | grep -i edge
   ls /Applications/ | grep -i safari
   ```

2. **Check Browser Location**: Browsers must be in `/Applications/` or `/System/Applications/`

3. **Verify Bundle Identifier**:
   ```bash
   mdls -name kMDItemCFBundleIdentifier /Applications/Google\ Chrome.app
   ```
   Should return a recognized bundle ID (e.g., `com.google.Chrome`)

4. **Supported Browsers**: Check [Supported Browsers](Supported-Browsers) list

5. **Browsers Without Manifests**: Some browsers (Arc, Maxthon, ChatGPT Atlas) don't include manifests. Use Chrome's manifest instead and change the domain when exporting. See [Loading Browser Manifests - Browsers Without Bundled Manifests](Loading-Browser-Manifests#browsers-without-bundled-manifests)

### "Manifest Not Found" Error

**Symptoms**: Error message when selecting a browser: "Manifest not found"

**Possible Causes**:
- Browser version doesn't include a policy manifest
- Manifest location changed in newer browser version
- Browser is not a policy-managed browser

**Solutions**:

1. **Update Browser**: Ensure you're using a recent version of the browser

2. **Check Manifest Exists**:
   ```bash
   ls /Applications/Google\ Chrome.app/Contents/Resources/*.manifest
   ```

3. **Verify Manifest Contents**:
   ```bash
   plutil -p /Applications/Google\ Chrome.app/Contents/Resources/com.google.Chrome.manifest/Contents/Resources/com.google.Chrome.manifest
   ```

4. **Safari Specific**: Safari's manifest may be in:
   ```
   /Applications/Safari.app/Contents/Resources/com.apple.Safari.manifest/
   ```

### "Invalid Manifest Format" Error

**Symptoms**: Browser loads but shows "Invalid manifest format"

**Possible Causes**:
- Corrupted manifest file
- Incompatible manifest version
- Safari missing `pfm_domain` key (should be handled automatically)

**Solutions**:

1. **Reinstall Browser**: Download and reinstall the browser from the vendor

2. **Check Manifest Integrity**:
   ```bash
   plutil -lint /Applications/Google\ Chrome.app/Contents/Resources/com.google.Chrome.manifest/Contents/Resources/com.google.Chrome.manifest
   ```

3. **Report Issue**: If problem persists, [report a bug](https://github.com/gilburns/BrowserConfigEditor/issues) with:
   - Browser name and version
   - macOS version
   - Error message

## Policy Configuration Issues

### Policy Editor Won't Open

**Symptoms**: Double-clicking or clicking Add doesn't open the policy editor

**Solutions**:

1. **Check Selection**: Ensure a policy is actually selected (highlighted) in the table

2. **Restart Application**: Close and reopen BrowserConfigEditor

3. **Check Console**: Open Console.app and filter for BrowserConfigEditor to see error messages

### Can't Save Policy Value - "Invalid JSON" Error

**Symptoms**: Dictionary policy shows JSON validation error when trying to save

**Common JSON Errors**:

❌ **Trailing comma**:
```json
{
  "name": "Test",
  "url": "https://example.com",  ← Remove this comma
}
```

✅ **Correct**:
```json
{
  "name": "Test",
  "url": "https://example.com"
}
```

❌ **Unquoted keys**:
```json
{name: "Test"}  ← Keys must be quoted
```

✅ **Correct**:
```json
{"name": "Test"}
```

❌ **Single quotes**:
```json
{'name': 'Test'}  ← Use double quotes
```

✅ **Correct**:
```json
{"name": "Test"}
```

**Solutions**:

1. **Copy Error Message**: The dialog shows the specific JSON error
2. **Use JSON Validator**: Paste into [JSONLint](https://jsonlint.com)
3. **Check Examples**: Look at the pre-populated template for correct format
4. **Read Documentation**: Click the policy documentation link for examples

### Policy Not Appearing in Available Policies

**Symptoms**: Can't find a policy you know should exist

**Solutions**:

1. **Clear Search**: Click the ✕ in search field to show all policies

2. **Check Browser**: Ensure you loaded the correct browser (Chrome vs. Edge policies may differ)

3. **Update Browser**: Policy may be new in a later browser version

4. **Check Spelling**: Policy names are case-sensitive and specific

5. **Search by Description**: Try searching for what the policy does, not just its name

## Export Issues

### Export Button Disabled

**Symptoms**: Can't click the Export button

**Cause**: No policies configured

**Solution**: Configure at least one policy first

### "Export Failed" Error

**Possible Causes**:
- Permission denied to write to selected location
- Disk full
- Invalid filename

**Solutions**:

1. **Choose Different Location**: Try exporting to Desktop or Documents

2. **Check Permissions**: Ensure you have write access to the target folder

3. **Check Disk Space**:
   ```bash
   df -h
   ```

4. **Avoid Special Characters**: Don't use `/`, `:`, or other special characters in filename

### Shell Script Not Executable

**Symptoms**: Can't run exported shell script, "Permission denied" error

**Solutions**:

1. **Check Permissions**:
   ```bash
   ls -l com.google.Chrome.sh
   ```
   Should show: `-rwxr-xr-x` (executable)

2. **Make Executable** (if needed):
   ```bash
   chmod +x com.google.Chrome.sh
   ```

3. **Run with Sudo**:
   ```bash
   sudo ./com.google.Chrome.sh
   ```

## Import Issues

### Import Button Disabled

**Symptoms**: Can't click Import button

**Cause**: No browser manifest loaded

**Solution**: Click "Select Browser..." and load a browser first

### "Invalid plist format" When Importing

**Solutions**:

1. **Validate Plist**:
   ```bash
   plutil -lint config.plist
   ```

2. **Check File Format**: Ensure it's actually a plist file:
   ```bash
   file config.plist
   ```

3. **Try Converting** (if binary):
   ```bash
   plutil -convert xml1 config.plist
   ```

### "Invalid JSON format" When Importing

**Solutions**:

1. **Validate JSON**:
   ```bash
   python3 -m json.tool config.json
   ```

2. **Check Encoding**: File must be UTF-8 encoded

3. **Remove BOM**: Remove byte-order mark if present:
   ```bash
   sed -i '' '1s/^\xEF\xBB\xBF//' config.json
   ```

### Policies Missing After Import

**Symptoms**: Imported but Configured Policies table is empty or incomplete

**Possible Causes**:
- Wrong browser loaded (policy names don't match)
- Policies deprecated/renamed in newer browser version
- File contains non-policy keys

**Solutions**:

1. **Verify Browser**: Ensure loaded browser matches the import file's domain

2. **Check File Contents**: Open the file and verify policy names exist

3. **Check Policy Names**: Compare import file policy names against Available Policies list

4. **Enable Logging**: Check Console.app for "Policy not found" warnings

## Deployment Issues

### Policies Not Applied in Browser

**Symptoms**: Exported and deployed policies, but browser doesn't show them as managed

**Solutions**:

1. **Verify File Location**:
   ```bash
   ls -l /Library/Preferences/com.google.Chrome.plist
   ```

2. **Check File Permissions**:
   ```bash
   sudo chmod 644 /Library/Preferences/com.google.Chrome.plist
   sudo chown root:wheel /Library/Preferences/com.google.Chrome.plist
   ```

3. **Validate Plist Syntax**:
   ```bash
   plutil -lint /Library/Preferences/com.google.Chrome.plist
   ```

4. **Restart Browser**: Completely quit and restart the browser

5. **Check Browser Policies Page**:
   - Chrome/Edge: Navigate to `chrome://policy` or `edge://policy`
   - Should show "Status: OK" and list your policies

6. **Check Domain Match**: Ensure plist filename matches browser bundle ID:
   - Chrome: `com.google.Chrome.plist`
   - Edge: `com.microsoft.edgemac.plist`

### MDM Not Applying Policies

**Solutions**:

1. **Verify Profile Installed**: Check System Settings → Privacy & Security → Profiles

2. **Check Domain Name**: Must match exactly (case-sensitive)

3. **Verify Upload**: Ensure plist/XML uploaded correctly to MDM

4. **Check Scoping/Assignment**: Verify device is in target group

5. **Force Profile Update**: In MDM, issue an "Update Inventory" or "Check-in" command

6. **Check Device Logs**: Use Console.app to view MDM and browser logs

7. **Review MDM Deployment Guide**: See **[MDM Deployment Guide](MDM-Deployment)** for platform-specific troubleshooting:
   - [Jamf Pro Troubleshooting](MDM-Deployment#verification--troubleshooting)
   - [Microsoft Intune Troubleshooting](MDM-Deployment#verification--troubleshooting)
   - [Other MDM Platforms](MDM-Deployment#verification--troubleshooting)

## Application Issues

### Application Won't Launch

**Solutions**:

1. **Check macOS Version**: Requires macOS 15.5 or later

2. **Check Architecture**: Ensure compatibility with your Mac (Apple Silicon or Intel)

3. **Verify Installation**: Re-download and reinstall

4. **Check Gatekeeper**:
   ```bash
   xattr -cr /Applications/BrowserConfigEditor.app
   ```

5. **View Crash Logs**: Check Console.app for crash reports

### Application Crashes

**Solutions**:

1. **Update macOS**: Ensure you're running latest macOS version

2. **Clear Preferences**:
   ```bash
   defaults delete com.gilburns.BrowserConfigEditor
   ```

3. **Reinstall Application**

4. **Report Bug**: Include:
   - Crash log from Console.app
   - Steps to reproduce
   - macOS version
   - Browser being configured

### Search Not Working

**Symptoms**: Typing in search field doesn't filter policies

**Solutions**:

1. **Click in Search Field**: Ensure field has focus

2. **Clear Search**: Click ✕ and try again

3. **Restart Application**

## Performance Issues

### Slow Policy Loading

**Symptoms**: Long delay when selecting browser

**Normal Behavior**: Initial load of large manifests (Chrome: 300+ policies) may take a few seconds

**If Excessively Slow**:
1. Check available RAM
2. Close other applications
3. Verify browser installation isn't corrupted

### Application Freezes

**Solutions**:

1. **Force Quit**: ⌘+Option+Esc → Select BrowserConfigEditor → Force Quit

2. **Check Activity Monitor**: Look for high CPU or memory usage

3. **Restart Mac**: If problem persists

## Getting Additional Help

If your issue isn't covered here:

1. **Check FAQ**: See [FAQ](FAQ) for common questions

2. **Review Documentation**: Check relevant wiki pages for your task

3. **Search Issues**: Look for similar problems in [GitHub Issues](https://github.com/gilburns/BrowserConfigEditor/issues)

4. **Report a Bug**: [Create a new issue](https://github.com/gilburns/BrowserConfigEditor/issues/new) with:
   - Detailed description of the problem
   - Steps to reproduce
   - Expected vs. actual behavior
   - macOS version
   - BrowserConfigEditor version
   - Browser name and version
   - Screenshots if applicable
   - Relevant error messages or logs

## Diagnostic Commands

Use these commands to gather diagnostic information:

```bash
# System info
sw_vers

# Browser info
/Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --version
/Applications/Microsoft\ Edge.app/Contents/MacOS/Microsoft\ Edge --version

# Check installed browsers
ls -la /Applications/ | grep -E "Chrome|Edge|Safari|Firefox|Brave|Opera|Vivaldi"

# Check deployed policies
ls -la /Library/Preferences/*.plist | grep -E "Chrome|edge|Safari|firefox"

# View current Chrome policies
defaults read /Library/Preferences/com.google.Chrome

# Validate plist
plutil -lint /Library/Preferences/com.google.Chrome.plist

# Check BrowserConfigEditor logs
log show --predicate 'process == "BrowserConfigEditor"' --last 1h
```

---

**Still Need Help?** Visit the [GitHub repository](https://github.com/gilburns/BrowserConfigEditor) or check the [FAQ](FAQ).
