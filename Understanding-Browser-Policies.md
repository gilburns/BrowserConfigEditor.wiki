# Understanding Browser Policies

Browser policies allow IT administrators to centrally configure and enforce browser settings across an organization. This guide explains what browser policies are, how they work, and why you might use them.

## What Are Browser Policies?

Browser policies are configuration settings that control browser behavior, features, and security settings. They allow administrators to:

- **Enforce security standards** (e.g., disable insecure protocols, require HTTPS)
- **Manage extensions** (e.g., force-install, blocklist, or allowlist extensions)
- **Configure defaults** (e.g., homepage, search engine, proxy settings)
- **Control features** (e.g., disable incognito mode, password manager, developer tools)
- **Set organizational preferences** (e.g., bookmarks, startup pages, managed certificates)

## How Browser Policies Work on macOS

On macOS, browser policies are stored as **property list (plist) files** that the browser reads at launch to enforce configured settings.

### Policy File Locations

Browser policies can be deployed to different locations depending on the deployment method:

**MDM-Deployed (Managed)**:
```
/Library/Managed Preferences/{domain}.plist
```

**Script/Manual Deployment (Unmanaged)**:
```
/Library/Preferences/{domain}.plist
```

**User Preferences**:
```
~/Library/Preferences/{domain}.plist
```

Where `{domain}` is the browser's bundle identifier:
- Chrome: `com.google.Chrome.plist`
- Edge: `com.microsoft.edgemac.plist`
- Safari: `com.apple.Safari.plist`
- Firefox: `org.mozilla.firefox.plist`

### Managed vs. Unmanaged Preferences

macOS enforces a hierarchy of preferences:

1. **MDM-Deployed Managed Preferences** (`/Library/Managed Preferences/`)
   - Deployed via MDM systems (Jamf, Intune, etc.)
   - Highest priority - cannot be overridden
   - Enforced system-wide

2. **Administrator Preferences** (`/Library/Preferences/`)
   - Deployed manually or via scripts
   - System-wide but can be overridden by managed preferences
   - Set by administrators

3. **User Preferences** (`~/Library/Preferences/`)
   - Set by individual users
   - Lowest priority - overridden by both managed and administrator preferences

**BrowserConfigEditor exports**:
- Plist/JSON files → For MDM deployment (installed to `/Library/Managed Preferences/`)
- Shell scripts → For manual deployment (installs to `/Library/Preferences/`)

**Recommendation**: Use MDM deployment for production to leverage `/Library/Managed Preferences/` and ensure policies cannot be overridden.

## Policy Manifests

Each browser includes a **policy manifest** file that defines all available policies. The manifest specifies:

- Policy name (e.g., `HomepageLocation`)
- Policy type (boolean, integer, string, array, dictionary)
- Valid targets (user, system)
- Valid values or ranges
- Localized titles and descriptions

BrowserConfigEditor reads these manifest files directly from installed browsers to ensure accuracy and completeness.

### Manifest Location

Manifests are located inside the browser's application bundle:
```
/Applications/{Browser}.app/Contents/Resources/{domain}.manifest/
```

### Browsers Without Manifests

**Important exceptions**:

- **Firefox**: Does not include a manifest file. BrowserConfigEditor provides a built-in Firefox manifest. This means new Firefox policies require a BrowserConfigEditor update to become available.

- **Some Chromium browsers** (Arc, Maxthon, ChatGPT Atlas): Don't include manifests but can use Chrome's manifest as they share the same policy framework. See [Loading Browser Manifests](Loading-Browser-Manifests#browsers-without-bundled-manifests) for details.

## Policy Types

Browser policies can be one of several data types:

### Boolean
Simple true/false settings
- **Example**: `BookmarkBarEnabled` (show/hide bookmarks bar)
- **Values**: `true` or `false`

### Integer
Numeric values, often with valid ranges
- **Example**: `DefaultCookiesSetting` (1=allow, 2=block)
- **Values**: Whole numbers, sometimes limited to specific values

### String
Text values for URLs, paths, or identifiers
- **Example**: `HomepageLocation` (e.g., `https://www.example.com`)
- **Values**: Any text string

### Array
Lists of values (strings, integers, or objects)
- **Example**: `RestoreOnStartupURLs` (list of URLs to open on startup)
- **Values**: Multiple items of the same type

### Dictionary
Complex structured data with key-value pairs
- **Example**: `ManagedBookmarks` (structured bookmark definitions)
- **Values**: JSON objects with specific schemas

### Other Types
- **Data**: Binary data (rare)
- **Date**: Timestamps (rare)
- **Real**: Floating-point numbers (rare)

## Policy Targets

Policies can target different scopes:

- **user**: Applies to individual user accounts
- **user-managed**: User-level settings managed by administrator
- **system**: Applies system-wide to all users

Most policies support multiple targets. BrowserConfigEditor shows the supported targets for each policy.

## Policy Enforcement

When a browser launches:

1. The browser reads policy files in order of precedence:
   - `/Library/Managed Preferences/{domain}.plist` (MDM-deployed, highest priority)
   - `/Library/Preferences/{domain}.plist` (administrator-deployed)
   - `~/Library/Preferences/{domain}.plist` (user preferences, lowest priority)
2. Configured policies override built-in defaults
3. UI elements for managed policies are typically:
   - Grayed out (non-editable)
   - Marked with a "Managed by your organization" indicator
4. Users cannot change managed settings through the browser UI
5. MDM-deployed policies in `/Library/Managed Preferences/` take absolute precedence

![Managed Policy Indicator](screenshots/browser-managed-indicator.png)
*Screenshot placeholder: Example of managed policy in browser UI*

## Common Use Cases

### Security Hardening
- Disable insecure protocols (SSL, TLS 1.0/1.1)
- Require safe browsing
- Block dangerous downloads
- Enforce password requirements

### Extension Management
- Force-install corporate extensions
- Block unapproved extensions
- Pin extensions to toolbar

### User Experience
- Set default homepage and search engine
- Configure startup behavior
- Manage bookmarks
- Configure proxy settings

### Compliance
- Disable incognito/private mode
- Enforce safe search
- Block access to specific sites
- Configure SSL certificate handling

## Policy Documentation

Each browser vendor provides official documentation for their policies:

- **Chrome**: [Chrome Enterprise Policies](https://chromeenterprise.google/policies/)
- **Edge**: [Microsoft Edge Browser Policies](https://learn.microsoft.com/en-us/deployedge/microsoft-edge-policies)
- **Firefox**: [Firefox Policy Templates](https://mozilla.github.io/policy-templates/)
- **Safari**: Safari policies are documented in Apple's Profile Reference

BrowserConfigEditor provides direct links to vendor documentation for each policy.

## Best Practices

1. **Test First**: Always test policy configurations on a test system before deploying widely
2. **Document Changes**: Keep records of which policies you've configured and why
3. **User Communication**: Inform users about managed settings to avoid confusion
4. **Regular Reviews**: Periodically review policies to ensure they still align with organizational needs
5. **Version Awareness**: Browser updates may add, remove, or change policies
6. **Minimal Configuration**: Only configure policies you actually need

## Related Topics

- **[Policy Types Reference](Policy-Types-Reference)** - Detailed guide to each policy type
- **[Configuring Policies](Configuring-Policies)** - How to configure policies in BrowserConfigEditor
- **[Export Formats](Export-Formats)** - Understanding deployment formats

---

**Next**: Learn how to [load browser manifests](Loading-Browser-Manifests) in BrowserConfigEditor.
