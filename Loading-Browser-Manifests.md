# Loading Browser Manifests

Before you can configure browser policies, you need to load the browser's policy manifest. This guide explains how to select and load browser manifests in BrowserConfigEditor.

## What is a Browser Manifest?

A browser manifest is a file included with each browser that defines all available policies, their types, valid values, and descriptions. BrowserConfigEditor reads these manifests directly from installed browsers to ensure you're working with the most current policy definitions.

## Loading a Browser

### Step 1: Click "Select Browser..."

In the toolbar at the top of the window, click the **"Select Browser..."** button.

![Toolbar with Select Browser Button](screenshots/toolbar-select-browser.png)
*Screenshot placeholder: Toolbar with Select Browser button highlighted*

### Step 2: Choose a Browser

A dialog appears showing all compatible browsers installed on your Mac. Each browser is displayed with:
- Browser icon
- Browser name
- Bundle identifier (domain)

![Browser Selection Dialog](screenshots/browser-selection-list.png)
*Screenshot placeholder: Browser selection dialog*

Compatible browsers include:
- Google Chrome
- Microsoft Edge
- Apple Safari
- Mozilla Firefox
- Brave Browser
- Opera
- Vivaldi
- And other Chromium-based browsers

**Select the browser** you want to configure and click **"Select"**.

### Step 3: Manifest Loads

BrowserConfigEditor will:
1. Locate the browser's manifest file inside the application bundle
2. Parse the manifest to extract all policy definitions
3. Load localized policy titles and descriptions
4. Display all available policies in the Available Policies table (left panel)

![Loaded Browser](screenshots/browser-loaded-policies.png)
*Screenshot placeholder: Main window after browser loaded with policies visible*

The toolbar updates to show:
- Browser icon
- Browser name and domain
- Total number of available policies

## Manifest Discovery Process

BrowserConfigEditor automatically discovers manifests using this process:

1. **Browser Bundle Check**: Verifies the selected file is a valid macOS `.app` bundle
2. **Manifest Location**: Looks for the manifest at:
   ```
   {Browser}.app/Contents/Resources/{domain}.manifest/
   ```
3. **Manifest Parsing**: Reads the manifest plist file containing policy definitions
4. **Localization Loading**: Loads localized strings from `Localizable.strings` for your language
5. **Policy Population**: Populates the Available Policies table with all policies

## Browsers Without Bundled Manifests

### Firefox

**Important**: Mozilla Firefox does **not** include a policy manifest in its application bundle. Instead, BrowserConfigEditor provides a bundled Firefox manifest within the application itself.

**What this means**:
- ✅ Firefox policies work normally in BrowserConfigEditor
- ⚠️ **Policy updates lag behind Firefox releases** - new policies added by Mozilla require a BrowserConfigEditor update
- 📦 The manifest is embedded in BrowserConfigEditor, not read from Firefox.app

**Best Practice**: Check for BrowserConfigEditor updates when Firefox adds new policies you want to configure.

### Chromium Browsers Without Manifests

Some Chromium-based browsers don't include their own policy manifests. For these browsers, you can use **Google Chrome's manifest** as a substitute, since they share the same underlying policy framework.

**Browsers known to lack bundled manifests**:
- **Arc Browser** (domain: `company.thebrowser.Browser`)
- **Maxthon** (domain: `com.maxthon.mac.Maxthon`)
- **ChatGPT Atlas** (domain: varies by version)

**Workaround**:
1. Load **Google Chrome** in BrowserConfigEditor
2. Configure your policies as normal
3. Export to your preferred format (plist, JSON, or shell script)
4. **Manually change the domain** in the exported file:
   - Original: `com.google.Chrome.plist`
   - New: `company.thebrowser.Browser.plist` (for Arc)

**Example**: Configuring Arc Browser
```bash
# 1. Export from Chrome configuration
# File: com.google.Chrome.plist

# 2. Rename file for Arc
mv com.google.Chrome.plist company.thebrowser.Browser.plist

# 3. Deploy to /Library/Preferences/
sudo cp company.thebrowser.Browser.plist /Library/Preferences/
sudo chmod 644 /Library/Preferences/company.thebrowser.Browser.plist
sudo chown root:wheel /Library/Preferences/company.thebrowser.Browser.plist
```

**Shell Script Method**:
If exporting as a shell script:
1. Export using Chrome manifest
2. Open the `.sh` file in a text editor
3. Find the line: `PLIST_PATH="/Library/Preferences/com.google.Chrome.plist"`
4. Change to: `PLIST_PATH="/Library/Preferences/company.thebrowser.Browser.plist"`
5. Save and deploy

**Important Notes**:
- ⚠️ Not all Chrome policies work in every Chromium browser - test thoroughly
- ⚠️ Some browsers may have custom or modified policies
- ⚠️ Browser-specific features (like Arc's "Spaces") won't have policies in Chrome's manifest
- ✅ Core Chromium policies (homepage, extensions, security) typically work across browsers

### Finding a Browser's Bundle Identifier

To use this workaround, you need the browser's bundle identifier (domain):

```bash
# Method 1: Using mdls
mdls -name kMDItemCFBundleIdentifier /Applications/Arc.app

# Method 2: Using defaults
defaults read /Applications/Arc.app/Contents/Info.plist CFBundleIdentifier

# Method 3: Using PlistBuddy
/usr/libexec/PlistBuddy -c "Print CFBundleIdentifier" /Applications/Arc.app/Contents/Info.plist
```

**Example output**: `company.thebrowser.Browser`

## Switching Browsers

You can switch between different browsers at any time:

1. Click **"Select Browser..."** again
2. Choose a different browser

**Note**: If you have unsaved configured policies, BrowserConfigEditor will warn you:

![Switch Browser Warning](screenshots/switch-browser-warning.png)
*Screenshot placeholder: Warning dialog when switching browsers with unsaved policies*

You can choose to:
- **Replace**: Discard current configuration and load new browser
- **Keep**: Cancel and keep current configuration
- **Cancel**: Return without switching

## Troubleshooting Manifest Loading

### Browser Not Appearing in List

**Cause**: Browser is not installed or BrowserConfigEditor doesn't recognize its bundle identifier.

**Solution**:
- Ensure the browser is installed in `/Applications/`
- Check if it's a supported browser (see [Supported Browsers](Supported-Browsers))

### "Manifest Not Found" Error

**Cause**: The browser doesn't include a policy manifest, or it's in an unexpected location.

**Solution**:
- Verify the browser version is up-to-date
- Some browsers may not include manifests in all versions
- Contact the browser vendor for manifest availability

### Safari-Specific Considerations

Safari's manifest is located in a system-protected directory:
```
/System/Applications/Safari.app/
```

BrowserConfigEditor can read Safari's manifest, but note:
- Safari uses a binary plist format for localizations
- Some Safari policies may have documentation gaps compared to Chrome/Edge
- Safari policy naming may differ from Chrome Enterprise conventions

### Firefox-Specific Considerations

If Firefox is not bundled with its manifest, BrowserConfigEditor may include a fallback manifest. Check the application's documentation for details about Firefox support.

## Manifest Information

Once a browser is loaded, you can view information about it:

### Browser Path
Hover over the browser icon in the toolbar to see a tooltip showing the full path to the browser application.

### Domain
The domain (bundle identifier) is displayed next to the browser name in the toolbar. This is important because it determines the filename for exported policies:
- Chrome: `com.google.Chrome.plist`
- Edge: `com.microsoft.edgemac.plist`
- Safari: `com.apple.Safari.plist`

### Policy Count
The total number of available policies is shown when you clear the search field. Typical counts:
- Chrome/Edge: 250-300+ policies
- Safari: 50-100 policies
- Firefox: 100-150 policies

## Best Practices

1. **Use Installed Browsers**: Always load the manifest from an installed browser rather than copying manifest files
2. **Keep Browsers Updated**: Newer browser versions may include new or updated policies
3. **Test with Target Version**: Load the manifest from the same browser version you're deploying to
4. **Documentation Access**: After loading, use the policy documentation links to understand each policy's purpose

## Next Steps

Once you've loaded a browser manifest:
- **[Configuring Policies](Configuring-Policies)** - Start adding and configuring policies
- **[Searching Policies](Configuring-Policies#searching-for-policies)** - Find specific policies quickly
- **[Understanding Policy Types](Policy-Types-Reference)** - Learn about different policy data types

---

**Need Help?** See [Troubleshooting](Troubleshooting) for common issues.
