# Supported Browsers

BrowserConfigEditor supports configuring policies for the following browsers on macOS. This page lists compatibility information and special considerations for each browser.

## Browsers with Bundled Manifests

These browsers include policy manifests in their application bundles and work directly with BrowserConfigEditor:

### Google Chrome
- **Bundle ID**: `com.google.Chrome`
- **Manifest**: ✅ Bundled with browser
- **Policy Count**: 250-300+ (varies by version)
- **Documentation**: https://chromeenterprise.google/policies/
- **Notes**: Gold standard for Chromium policy implementation

### Microsoft Edge
- **Bundle ID**: `com.microsoft.edgemac`
- **Manifest**: ✅ Bundled with browser
- **Policy Count**: 250-300+ (varies by version)
- **Documentation**: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies
- **Notes**: Based on Chromium, shares most Chrome policies plus Microsoft-specific additions

### Apple Safari
- **Bundle ID**: `com.apple.Safari`
- **Manifest**: ✅ Bundled with browser (in binary plist format)
- **Policy Count**: 50-100 (varies by macOS version)
- **Documentation**: Apple Profile Manager documentation
- **Notes**:
  - Manifest uses binary plist for localizations
  - Some policies may have incomplete documentation
  - Fewer policies than Chrome/Edge

### Brave Browser
- **Bundle ID**: `com.brave.Browser`
- **Manifest**: ✅ Bundled with browser
- **Policy Count**: 250-300+ (Chromium-based)
- **Documentation**: https://support.brave.app/hc/en-us/articles/360039248271-Group-Policy
- **Notes**:
  - Includes standard Chromium policies
  - Some Brave-specific policies (e.g., TorDisabled)
  - Policies marked as "Brave" in documentation

### Opera
- **Bundle ID**: `com.operasoftware.Opera`
- **Manifest**: ✅ Bundled with browser
- **Policy Count**: 250-300+ (Chromium-based)
- **Documentation**: Chromium policies generally apply
- **Notes**: Based on Chromium, supports most Chrome policies

### Vivaldi
- **Bundle ID**: `com.vivaldi.Vivaldi`
- **Manifest**: ✅ Bundled with browser
- **Policy Count**: 250-300+ (Chromium-based)
- **Documentation**: Chromium policies generally apply
- **Notes**: Based on Chromium, supports most Chrome policies

### Other Chromium Browsers
Additional Chromium-based browsers that include manifests:
- **Avast Secure Browser**: `com.avast.browser`
- **Ecosia**: `org.ecosia.browser`
- **Epic Privacy Browser**: `com.hiddenreflex.Epic`
- **Naver Whale**: `com.naver.Whale`
- **QQ Browser**: `com.tencent.qqbrowserappmac`
- **UC Browser**: `org.uc.UC`

## Browsers with Embedded Manifests

### Mozilla Firefox
- **Bundle ID**: `org.mozilla.firefox`
- **Manifest**: ⚠️ **Provided by BrowserConfigEditor** (not bundled with Firefox)
- **Policy Count**: 100-150
- **Documentation**: https://mozilla.github.io/policy-templates/
- **Important Notes**:
  - Firefox does **not** include a manifest in its application bundle
  - BrowserConfigEditor includes a built-in Firefox manifest
  - **New Firefox policies require a BrowserConfigEditor update** to become available
  - Policy support may lag behind the latest Firefox release
  - Check for BrowserConfigEditor updates when Firefox adds new policies

**Why Firefox doesn't bundle a manifest**: Mozilla uses a different policy distribution system (JSON files in specific locations) rather than Apple's manifest format. BrowserConfigEditor provides the manifest to enable the same GUI experience.

## Chromium Browsers Without Manifests

These browsers don't include policy manifests but can be configured using Chrome's manifest:

### Arc Browser
- **Bundle ID**: `company.thebrowser.Browser`
- **Manifest**: ❌ Not included
- **Workaround**: Use Chrome manifest, change domain when exporting
- **Compatibility**: Core Chromium policies work; Arc-specific features not available
- **Notes**:
  - Arc's unique features (Spaces, Boosts, etc.) don't have policies
  - Standard browser policies (homepage, extensions, security) typically work

### Maxthon
- **Bundle ID**: `com.maxthon.mac.Maxthon`
- **Manifest**: ❌ Not included
- **Workaround**: Use Chrome manifest, change domain when exporting
- **Compatibility**: Core Chromium policies work
- **Notes**: Test thoroughly - some policies may not work

### ChatGPT Atlas
- **Bundle ID**: Varies by version
- **Manifest**: ❌ Not included
- **Workaround**: Use Chrome manifest, change domain when exporting
- **Compatibility**: Core Chromium policies work
- **Notes**:
  - Bundle ID may change between versions
  - Find actual bundle ID using: `mdls -name kMDItemCFBundleIdentifier /Applications/[App].app`

### Other Chromium Browsers Without Manifests

Many smaller Chromium-based browsers don't include manifests. The Chrome manifest workaround typically works for:
- Standard browsing policies (homepage, startup behavior)
- Extension management
- Security settings
- Cookie/privacy controls

## Using Chrome Manifest for Browsers Without Manifests

**Step-by-step process**:

1. **Load Chrome** in BrowserConfigEditor
2. **Configure policies** as normal
3. **Export** to your preferred format (plist, JSON, or shell script)
4. **Find the target browser's bundle ID**:
   ```bash
   mdls -name kMDItemCFBundleIdentifier /Applications/YourBrowser.app
   ```
5. **Change the domain** in the exported file:
   - **Plist**: Rename file to `{bundle-id}.plist`
   - **JSON**: Rename file and update any internal domain references
   - **Shell Script**: Edit the `PLIST_PATH` variable

**Example for Arc**:
```bash
# Export from Chrome configuration
# File: com.google.Chrome.plist

# Rename for Arc
mv com.google.Chrome.plist company.thebrowser.Browser.plist

# Deploy
sudo cp company.thebrowser.Browser.plist /Library/Preferences/
sudo chmod 644 /Library/Preferences/company.thebrowser.Browser.plist
sudo chown root:wheel /Library/Preferences/company.thebrowser.Browser.plist
```

**Important**:
- ⚠️ Not all Chrome policies work in every Chromium browser
- ⚠️ Browser-specific features won't have policies
- ⚠️ Always test thoroughly before deploying widely
- ✅ Core policies (homepage, bookmarks, security) usually work

See [Loading Browser Manifests - Browsers Without Bundled Manifests](Loading-Browser-Manifests#browsers-without-bundled-manifests) for detailed instructions.

## Browser Compatibility Matrix

| Browser | Manifest Source | Policy Updates | Chromium Base | Notes |
|---------|----------------|----------------|---------------|-------|
| **Chrome** | Bundled | Automatic | Yes | Reference implementation |
| **Edge** | Bundled | Automatic | Yes | Microsoft additions |
| **Safari** | Bundled | Automatic | No | Apple native |
| **Firefox** | BrowserConfigEditor | Requires app update | No | Mozilla policies |
| **Brave** | Bundled | Automatic | Yes | Brave-specific additions |
| **Opera** | Bundled | Automatic | Yes | Standard Chromium |
| **Vivaldi** | Bundled | Automatic | Yes | Standard Chromium |
| **Arc** | Use Chrome | Manual domain change | Yes | Limited testing |
| **Maxthon** | Use Chrome | Manual domain change | Yes | Limited testing |
| **ChatGPT Atlas** | Use Chrome | Manual domain change | Yes | Limited testing |

## Determining if a Browser is Supported

To check if a browser can be configured:

1. **Check for bundled manifest**:
   ```bash
   ls /Applications/YourBrowser.app/Contents/Resources/*.manifest
   ```
   - If found: Browser works directly with BrowserConfigEditor
   - If not found: Try Chrome manifest workaround

2. **Check if Chromium-based**:
   ```bash
   # Look for Chromium in the binary
   strings /Applications/YourBrowser.app/Contents/MacOS/* | grep -i chromium
   ```
   - If Chromium-based: Chrome manifest likely compatible
   - If not: Policies may not work

3. **Test configuration**:
   - Configure a simple policy (like homepage)
   - Deploy to test system
   - Verify policy appears in browser

## Adding Support for New Browsers

If you have a browser that's not listed here:

1. **Check for manifest** in the application bundle
2. **Test if it's Chromium-based** (use Chrome manifest)
3. **Report success or issues** on [GitHub Issues](https://github.com/gilburns/BrowserConfigEditor/issues)
4. Help expand this compatibility list!

## Browser Version Considerations

- **Policies change over time**: Browsers add, modify, or deprecate policies
- **Keep browsers updated**: Newer versions may have more/different policies
- **Match versions**: Configure using the same browser version you'll deploy to
- **Test thoroughly**: Always test policies on target browser version before wide deployment

## Related Pages

- **[Loading Browser Manifests](Loading-Browser-Manifests)** - How to load browsers in BrowserConfigEditor
- **[Understanding Browser Policies](Understanding-Browser-Policies)** - What browser policies are
- **[Troubleshooting](Troubleshooting)** - Fix browser loading issues

---

**Don't see your browser?** Try the Chrome manifest workaround or [open an issue](https://github.com/gilburns/BrowserConfigEditor/issues) to request support.
