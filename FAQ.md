# Frequently Asked Questions (FAQ)

Common questions about BrowserConfigEditor and browser policy management.

## General Questions

### What is BrowserConfigEditor?

BrowserConfigEditor is a macOS application that provides a graphical interface for creating and editing browser policy configuration files. Instead of manually editing XML plist files, you can use a visual editor to configure policies and export them for deployment.

### Is BrowserConfigEditor free?

Yes, BrowserConfigEditor is open source and free to use under the MIT License. See the [GitHub repository](https://github.com/gilburns/BrowserConfigEditor) for the source code.

### Which browsers are supported?

BrowserConfigEditor supports:
- Google Chrome
- Microsoft Edge
- Apple Safari
- Mozilla Firefox
- Brave Browser
- Opera
- Vivaldi
- Other Chromium-based browsers

See [Supported Browsers](Supported-Browsers) for the complete list.

### Do I need an MDM to use browser policies?

No, but MDM makes deployment and management much easier. You can also:
- Manually copy plist files to `/Library/Preferences/`
- Use shell scripts (exported by BrowserConfigEditor)
- Use configuration management tools (Ansible, Puppet, etc.)

However, MDM provides centralized management, reporting, and easy updates.

See **[MDM Deployment Guide](MDM-Deployment)** for step-by-step instructions for major MDM platforms.

### Which MDM platforms are supported?

BrowserConfigEditor exports standard macOS configuration profiles that work with **any** MDM solution. Detailed guides are available for:

- **Jamf Pro** - Most popular enterprise Mac MDM
- **Microsoft Intune** - Microsoft's cross-platform MDM
- **Mosyle** - Popular education and business MDM
- **Kandji** - Modern Apple device management
- **Addigy** - Cloud-based Mac management
- **SimpleMDM** - Streamlined Mac/iOS management

Plus generic instructions for other platforms. See **[MDM Deployment Guide](MDM-Deployment)** for platform-specific steps.

### What's the difference between BrowserConfigEditor and editing plists manually?

| Feature | BrowserConfigEditor | Manual Editing |
|---------|---------------------|----------------|
| **Learning Curve** | Low - visual interface | High - requires XML/plist knowledge |
| **Policy Discovery** | Browse all available policies | Must reference documentation |
| **Validation** | Built-in type validation | Manual validation needed |
| **Documentation** | Direct links for each policy | Must search vendor docs |
| **Error Prevention** | GUI prevents invalid values | Easy to make syntax errors |
| **Speed** | Fast for complex configurations | Slow and error-prone |

## Browser & Policy Questions

### How do I know which policies to configure?

Common starting points:
1. **Security**: Disable insecure features, enforce safe browsing
2. **User Experience**: Set homepage, startup behavior, bookmarks
3. **Extensions**: Force-install corporate extensions, block others
4. **Compliance**: Disable private browsing, control downloads

Research your organization's requirements and consult browser policy documentation.

### Can I configure policies for multiple browsers?

Yes, but you must configure each browser separately:
1. Load Chrome → Configure → Export
2. Load Edge → Configure → Export
3. Load Firefox → Configure → Export

Some policies have the same names across Chromium browsers (Chrome, Edge, Brave, etc.), so you may be able to reuse JSON files with minor edits.

### Does Firefox include a policy manifest?

No. Firefox does not bundle a policy manifest in its application. BrowserConfigEditor provides a built-in Firefox manifest.

**Important implications**:
- Firefox policies work normally in BrowserConfigEditor
- When Mozilla adds new Firefox policies, you must **wait for a BrowserConfigEditor update** to access them
- The Firefox manifest version may lag behind the latest Firefox release

Check for BrowserConfigEditor updates when Firefox introduces new policies you need.

### Can I configure Arc, Maxthon, or other Chromium browsers without manifests?

Yes! Many Chromium-based browsers don't include policy manifests, but they support the same policies as Chrome.

**Workaround**:
1. Load **Google Chrome** in BrowserConfigEditor
2. Configure policies as normal
3. Export to plist, JSON, or shell script
4. **Change the domain** (bundle identifier) to match your browser:
   - Arc: `company.thebrowser.Browser`
   - Maxthon: `com.maxthon.mac.Maxthon`
   - ChatGPT Atlas: varies by version

**Example for Arc**:
- Export: `com.google.Chrome.plist`
- Rename to: `company.thebrowser.Browser.plist`
- Deploy to `/Library/Preferences/`

See [Loading Browser Manifests - Browsers Without Bundled Manifests](Loading-Browser-Manifests#browsers-without-bundled-manifests) for detailed instructions.

**Note**: Not all Chrome policies may work in every Chromium browser - always test before deploying.

### Why are some policy titles and descriptions blank?

This can happen when:
- The browser manifest doesn't include localized strings for that policy
- The policy is deprecated or experimental
- Localization files are missing or incomplete

The policy name is always shown, which you can look up in vendor documentation.

### What happens if I configure a policy incorrectly?

Browsers validate policies at launch:
- **Invalid syntax**: Policy is ignored, browser uses default
- **Wrong type**: Policy is ignored (e.g., string value for boolean policy)
- **Invalid value**: Policy is ignored (e.g., URL that's not a valid URL)

Check `chrome://policy` or `edge://policy` in the browser to see which policies were applied successfully.

### Can I configure user-level policies instead of system-level?

BrowserConfigEditor creates files for `/Library/Preferences/` (system-level). For user-level policies:
- Deploy to `~/Library/Preferences/` instead
- Note that system policies override user policies
- MDM typically deploys system-level policies

### Do policies work for all users on a Mac?

Yes, when deployed to `/Library/Preferences/`, policies apply to all users on the system. Use MDM scoping to target specific user groups if needed.

## Configuration Questions

### How many policies should I configure?

**Recommendation**: Only configure policies you actually need.

- **Minimal**: 5-10 critical security/UX policies
- **Moderate**: 15-30 policies for typical enterprise use
- **Comprehensive**: 50+ policies for highly controlled environments

More policies = more complexity and potential for conflicts.

### Can I have multiple configurations for the same browser?

Yes, common use cases:
- **Development vs. Production**: Test configurations before deploying
- **Department-specific**: Different policies for different teams (via MDM scoping)
- **Version control**: Maintain historical versions

Use descriptive filenames: `chrome-policies-dev.plist`, `chrome-policies-prod.plist`

### How do I know if a policy worked?

**In Browser**:
1. Navigate to `chrome://policy` (Chrome) or `edge://policy` (Edge) or `about:policies` (Firefox)
2. Check "Status" column (should say "OK")
3. Verify policy appears in the list with correct value
4. Managed settings in browser UI show "Managed by your organization"

**System Check**:
```bash
defaults read /Library/Preferences/com.google.Chrome PolicyName
```

### Can I delete a policy from the deployed plist?

To remove a deployed policy:
1. Import the plist into BrowserConfigEditor
2. Remove the unwanted policy
3. Re-export and re-deploy

Or manually edit the plist:
```bash
sudo defaults delete /Library/Preferences/com.google.Chrome PolicyName
```

## Export & Deployment Questions

### Which export format should I use?

Quick decision guide:
- **Have Jamf/Kandji/Mosyle**: Use `.plist`
- **Have Microsoft Intune**: Use `.xml` (Intune XML)
- **Need cross-platform**: Use `.json`
- **No MDM/Quick testing**: Use `.sh` (Shell Script)

See [Export Formats](Export-Formats) for detailed comparison.

### Can I edit the exported files?

Yes, all export formats are text files:
- **plist**: Edit with Xcode, BBEdit, or text editor
- **JSON**: Edit with any text editor
- **Shell Script**: Edit the embedded plist section
- **Intune XML**: Edit with text editor

**Caution**: Hand-editing can introduce syntax errors. Validate after editing.

### Do I need to restart Macs after deploying policies?

No, but you must **restart the browser**:
1. Completely quit the browser (⌘+Q, not just close windows)
2. Relaunch the browser
3. Policies take effect immediately *
* There are a few Chrome policies that do not take affect until the next launch. Most do not require that.

### How do I update deployed policies?

**With MDM**:
1. Import the current configuration into BrowserConfigEditor
2. Make changes
3. Export
4. Update the MDM Configuration Profile
5. Devices check in and apply updates

**With Shell Script**:
1. Make changes in BrowserConfigEditor
2. Export new shell script
3. Deploy and run on target machines
4. Users restart browsers

### Can I deploy the same configuration to Windows or Linux?

Chrome and Edge policies are largely cross-platform:
- **Windows**: Convert to Windows registry format or use JSON with policy management tools
- **Linux**: Use JSON format in `/etc/opt/chrome/policies/managed/`

BrowserConfigEditor's JSON export works well as a starting point for cross-platform deployments.

## Import Questions

### Can I import policies from my existing MDM?

If your MDM can export the Configuration Profile as a plist:
1. Export the profile from MDM
2. Extract the browser policy section
3. Ensure it's just the policy dictionary (no MDM wrappers)
4. Import into BrowserConfigEditor

Note: Some MDMs wrap policies in additional metadata that must be removed.

### Why don't all policies import?

BrowserConfigEditor only imports policies that exist in the loaded browser's manifest:
- **Deprecated policies**: Old policy names that no longer exist are skipped
- **Custom keys**: Non-standard keys are ignored
- **Wrong browser**: Chrome policies won't import into Edge manifest (unless policy names match)

Check the console/logs for warnings about skipped policies.

### Can I merge two configuration files?

Not directly. Workaround:
1. Import first file
2. Manually note the policies
3. Import second file (this clears the first)
4. Manually re-add policies from the first file
5. Export the merged result

Or use a text editor to merge JSON files before importing.

## Troubleshooting Questions

### Why can't BrowserConfigEditor find my browser?

Possible reasons:
1. **Not installed**: Browser isn't in `/Applications/`
2. **Non-standard location**: Browsers must be in `/Applications/` or `/System/Applications/`
3. **Not supported**: Check [Supported Browsers](Supported-Browsers) list

### Policies show in BrowserConfigEditor but not in the browser. Why?

Common causes:
1. **File not deployed**: plist isn't in `/Library/Preferences/`
2. **Wrong filename**: Must match bundle ID exactly (e.g., `com.google.Chrome.plist`)
3. **Wrong permissions**: Must be owned by root:wheel with 644 permissions
4. **Syntax error**: Validate plist with `plutil -lint`
5. **Browser not restarted**: Quit and relaunch browser completely

See [Troubleshooting](Troubleshooting#policies-not-applied-in-browser) for detailed solutions.

### I exported a shell script but can't run it. Why?

Two common issues:

**Permission denied when running**:
```bash
chmod +x script.sh
sudo ./script.sh
```

**Not running as root**:
```bash
sudo ./script.sh  # Must use sudo
```

### Dictionary policies keep showing JSON errors. Help!

Common JSON mistakes:
- Trailing commas
- Unquoted keys
- Single quotes instead of double quotes
- Missing brackets/braces

Use the error message to identify the specific issue. See [Troubleshooting](Troubleshooting#cant-save-policy-value---invalid-json-error) for examples.

## Technical Questions

### Where does BrowserConfigEditor get policy definitions?

BrowserConfigEditor reads policy manifests directly from installed browsers:
```
/Applications/{Browser}.app/Contents/Resources/{domain}.manifest/
```

This ensures policy definitions are always current with the installed browser version.

### Does BrowserConfigEditor require internet access?

No. All functionality works offline, except:
- Clicking documentation links (opens browser vendor documentation)
- Downloading updates (if implemented)

### Is my data sent anywhere?

No. BrowserConfigEditor runs entirely locally. No data is transmitted or collected.

### Can I automate BrowserConfigEditor?

BrowserConfigEditor is a GUI application without a command-line interface. For automation:
- Export configurations and manage them with version control
- Use plutil and defaults commands to script policy file creation
- Consider building custom tooling using the concepts from BrowserConfigEditor

### What's the difference between a policy manifest and a policy configuration?

- **Manifest**: Browser-provided file that *defines* available policies (read-only, comes with browser)
- **Configuration**: Your exported file that *sets* policy values (what you create with BrowserConfigEditor)

## Best Practices Questions

### Should I configure every policy?

No. Only configure policies you need. Reasons:
- Fewer policies = simpler management
- Reduces chance of conflicts
- Easier troubleshooting
- Browser defaults often work fine

### How often should I review policies?

Recommended schedule:
- **After browser updates**: Check for new or changed policies
- **Quarterly**: Review if policies still align with needs
- **After incidents**: Adjust policies based on security events
- **During org changes**: Update when business requirements change

### Should I use JSON or plist for version control?

**JSON** is better for version control:
- More human-readable in diffs
- Better Git integration
- Easier to review changes
- Platform-independent

### How do I document why policies are set?

1. **Filename**: Use descriptive names (`chrome-security-hardened.plist`)
2. **Version Control**: Use Git commit messages
3. **Separate Doc**: Maintain a README or spreadsheet explaining each policy
4. **MDM**: Use profile description fields

### Can I test policies before deployment?

Yes, recommended approach:
1. Export shell script
2. Run on a test Mac: `sudo ./test-policies.sh`
3. Launch browser and verify behavior
4. Check `chrome://policy` for issues
5. If good, deploy via MDM

## macOS Version Questions

### What macOS version do I need?

BrowserConfigEditor requires **macOS 15.5 or later**.

### Will it work on older macOS versions?

No, the app is built for macOS 15.5+. For older macOS, you'll need to edit plists manually or find alternative tools.

### Does it work on Apple Silicon and Intel Macs?

Yes, BrowserConfigEditor is a universal binary supporting both architectures.

## Getting More Help

### Where can I get help if my question isn't answered?

1. Check [Troubleshooting](Troubleshooting) guide
2. Search [GitHub Issues](https://github.com/gilburns/BrowserConfigEditor/issues)
3. Review vendor documentation (Chrome, Edge, Firefox, Safari)
4. Ask in community forums (MacAdmins Slack, r/macsysadmin)
5. Create a [GitHub Issue](https://github.com/gilburns/BrowserConfigEditor/issues/new)

### How can I contribute to BrowserConfigEditor?

See [Contributing](Contributing) for information about:
- Reporting bugs
- Requesting features
- Contributing code
- Improving documentation

### Where is the official browser policy documentation?

- **Brave**: https://support.brave.app/hc/en-us/articles/360039248271-Group-Policy
- **Chrome**: https://chromeenterprise.google/policies/
- **Edge**: https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies
- **Firefox**: https://mozilla.github.io/policy-templates/
- **Safari**: We all wish that is was documented.

---

**Still have questions?** Check the [Troubleshooting](Troubleshooting) guide or [create an issue](https://github.com/gilburns/BrowserConfigEditor/issues/new).
