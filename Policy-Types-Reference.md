# Policy Types Reference

This guide provides detailed information about each policy data type you'll encounter in BrowserConfigEditor.

## Overview

Browser policies can be one of several data types. Understanding these types helps you configure policies correctly and troubleshoot validation errors.

## Common Policy Types

| Type | Description | Example Use Case |
|------|-------------|------------------|
| **Boolean** | True/false values | Enable/disable features |
| **Integer** | Whole numbers | Numeric settings, option selections |
| **String** | Text values | URLs, paths, identifiers |
| **Array** | Lists of values | Multiple URLs, extension IDs |
| **Dictionary** | Structured data | Complex configurations with multiple fields |

## Less Common Types

| Type | Description | Example Use Case |
|------|-------------|------------------|
| **Data** | Binary data | Certificates, encoded data |
| **Date** | Timestamps | Expiration dates, scheduled actions |
| **Real** | Floating-point numbers | Percentages, ratios |

---

## Boolean Policies

### Description
Simple true/false values that enable or disable features.

### Editor Interface

![Boolean Editor](screenshots/boolean-editor-checkbox.png)

- ☑ **Checked** = `true`
- ☐ **Unchecked** = `false`

### Common Examples

| Policy Name | Purpose |
|-------------|---------|
| `BookmarkBarEnabled` | Show/hide bookmarks bar |
| `PasswordManagerEnabled` | Enable/disable password manager |
| `IncognitoModeAvailability` | Allow/block private browsing mode |
| `AutofillCreditCardEnabled` | Enable credit card autofill |
| `TranslateEnabled` | Enable page translation |

### File Format

**Property List (XML)**:
```xml
<key>BookmarkBarEnabled</key>
<true/>

<key>PasswordManagerEnabled</key>
<false/>
```

**JSON**:
```json
{
  "BookmarkBarEnabled": true,
  "PasswordManagerEnabled": false
}
```

### Validation

- Must be exactly `true` or `false`
- Case-sensitive in JSON
- Cannot be empty or null

### Tips

- Boolean policies are the simplest and least error-prone
- Most feature toggles use boolean types
- Default values vary by policy (check vendor documentation)

---

## Integer Policies

### Description
Whole numbers, often representing options, counts, or numeric settings.

### Editor Interface

#### With Predefined Values (Range List)

![Integer Popup](screenshots/integer-popup-menu.png)

When a policy has a defined set of valid values (range list), BrowserConfigEditor shows a popup menu.

**Example**: `DefaultCookiesSetting`
- 1 = Allow cookies
- 2 = Block cookies
- 4 = Keep cookies for session only

#### Without Predefined Values

![Integer Text Field](screenshots/integer-text-input.png)

For unrestricted integers, enter any whole number.

### Common Examples

| Policy Name                    | Type         | Purpose                        |
| ------------------------------ | ------------ | ------------------------------ |
| `DefaultCookiesSetting`        | Range list   | Cookie behavior (1, 2, 4)      |
| `MaxConnectionsPerProxy`       | Unrestricted | Max proxy connections          |
| `DefaultSearchProviderVersion` | Unrestricted | Search provider version number |
| `DiskCacheSize`                | Unrestricted | Cache size in bytes            |

### File Format

**Property List (XML)**:
```xml
<key>DefaultCookiesSetting</key>
<integer>1</integer>

<key>MaxConnectionsPerProxy</key>
<integer>100</integer>
```

**JSON**:
```json
{
  "DefaultCookiesSetting": 1,
  "MaxConnectionsPerProxy": 100
}
```

### Validation

- Must be a whole number (no decimals)
- If range list exists, value must be in the list
- Cannot be empty
- Some policies have min/max ranges (check documentation)

### Tips

- Always check policy documentation for valid values
- Range list policies show descriptions for each value
- Negative integers are allowed unless documented otherwise
- Watch for very large numbers (could indicate bytes vs. kilobytes)

---

## String Policies

### Description
Text values including URLs, file paths, identifiers, or free-form text.

### Editor Interface

![String Editor](screenshots/string-text-field.png)

Simple text field for entering string values.

### Common Examples

| Policy Name                      | Value Type     | Example                                         |
| -------------------------------- | -------------- | ----------------------------------------------- |
| `HomepageLocation`               | URL            | `https://www.example.com`                       |
| `DefaultSearchProviderSearchURL` | URL template   | `https://www.google.com/search?q={searchTerms}` |
| `DownloadDirectory`              | File path      | `/Users/Shared/Downloads`                       |
| `AuthServerAllowlist`            | Domain list    | `*.example.com,*.internal.local`                |
| `ProxyServer`                    | Server address | `proxy.example.com:8080`                        |

### File Format

**Property List (XML)**:
```xml
<key>HomepageLocation</key>
<string>https://www.example.com</string>

<key>DownloadDirectory</key>
<string>/Users/Shared/Downloads</string>
```

**JSON**:
```json
{
  "HomepageLocation": "https://www.example.com",
  "DownloadDirectory": "/Users/Shared/Downloads"
}
```

### Validation

- Can contain any text (unless documented otherwise)
- Some policies validate format (URLs must be valid URLs, etc.)
- Empty strings may or may not be allowed (policy-specific)

### Special String Formats

#### URLs
- Must include protocol: `https://example.com` not `example.com`
- Valid protocols: `http://`, `https://`, `file://`, etc.

#### File Paths
- macOS paths: `/Users/Shared/folder/file.txt`
- May support variables: `${user_name}`, `${machine_name}`

#### Domain Lists
- Comma-separated: `domain1.com,domain2.com`
- May support wildcards: `*.example.com`

#### Template Strings
- May include variables: `{searchTerms}`, `{username}`

### Tips

- Copy-paste URLs to avoid typos
- Test file paths exist before deploying
- Check if wildcards are supported for domain policies
- Some string policies are case-sensitive

---

## Array Policies

### Description
Lists of values (strings, integers, booleans, or objects). Used when a policy needs multiple values.

### Editor Interface

![Array Editor](screenshots/array-editor-table.png)

BrowserConfigEditor provides a specialized array editor:
- **+ button**: Add new item
- **- button**: Remove selected item
- **Table**: View and edit items inline

### Array Item Types

Arrays can contain:

#### String Arrays
Most common array type.

**Example**: `RestoreOnStartupURLs` (URLs to open on startup)
```json
[
  "https://www.example.com",
  "https://mail.example.com",
  "https://calendar.example.com"
]
```

#### Integer Arrays
Less common, used for numeric lists.

**Example**: `AudioCaptureAllowedUrls` (deprecated in some browsers)
```json
[1, 2, 3, 4]
```

#### Boolean Arrays
Rare, used for lists of true/false flags.

**Example**: Feature flag arrays
```json
[true, false, true]
```

#### Object Arrays (Array of Dictionaries)
Complex arrays where each item is a structured object. See [Dictionary Policies](#dictionary-policies) for details.

**Example**: `ManagedBookmarks`
```json
[
  {
    "name": "Company Site",
    "url": "https://www.example.com"
  },
  {
    "name": "Support",
    "url": "https://support.example.com"
  }
]
```

### Common Examples

| Policy Name | Item Type | Purpose |
|-------------|-----------|---------|
| `RestoreOnStartupURLs` | String | URLs to open on startup |
| `ExtensionInstallForcelist` | String | Extensions to force-install |
| `URLBlocklist` | String | URLs to block |
| `URLAllowlist` | String | Exceptions to URLBlocklist |
| `CookiesAllowedForUrls` | String | URLs allowed to set cookies |
| `ManagedBookmarks` | Object | Managed bookmarks (complex) |

### File Format

**Property List (XML)**:
```xml
<key>RestoreOnStartupURLs</key>
<array>
    <string>https://www.example.com</string>
    <string>https://mail.example.com</string>
    <string>https://calendar.example.com</string>
</array>
```

**JSON**:
```json
{
  "RestoreOnStartupURLs": [
    "https://www.example.com",
    "https://mail.example.com",
    "https://calendar.example.com"
  ]
}
```

### Validation

- Must be a proper array (enclosed in `[ ]`)
- All items must be the same type
- Empty arrays `[]` may be allowed (policy-specific)
- Order may matter for some policies

### Extension ID Format

Many array policies use extension IDs:

**Format**: `extensionID` or `extensionID;updateURL`

**Example**:
```
"ExtensionInstallForcelist": [
  "cjpalhdlnbpafiamejdnhcphjbkeiagm",
  "abcdefghijklmnopqrstuvwxyzabcdef;https://example.com/update.xml"
]
```

### Tips

- Start with one item to test before adding many
- Check if order matters (startup URLs are in order, blocklists aren't)
- Use consistent formatting (all URLs with or without trailing slash)
- For extension IDs, get them from chrome://extensions (Developer mode)

---

## Dictionary Policies

### Description
Structured data with key-value pairs, also known as objects in JSON. Used for complex configurations with multiple related settings.

### Editor Interface

![Dictionary Editor](screenshots/dictionary-json-editor.png)

BrowserConfigEditor provides:
- **Structure hint**: Label indicating expected format
- **JSON editor**: Text area for entering JSON
- **Template**: Pre-populated example structure
- **Validation**: Checks JSON syntax before saving

### Common Dictionary Structures

#### Single Object (Key-Value Pairs)

**Example**: `ProxySettings`
```json
{
  "ProxyMode": "fixed_servers",
  "ProxyServer": "proxy.example.com:8080",
  "ProxyBypassList": "*.local,localhost"
}
```

#### Array of Objects

**Example**: `ManagedBookmarks`
```json
[
  {
    "name": "Company Homepage",
    "url": "https://www.example.com"
  },
  {
    "name": "IT Support",
    "url": "https://support.example.com"
  },
  {
    "name": "Resources",
    "children": [
      {"name": "HR Portal", "url": "https://hr.example.com"},
      {"name": "Training", "url": "https://training.example.com"}
    ]
  }
]
```

#### Nested Objects

**Example**: Complex policy with multiple levels
```json
{
  "servers": {
    "primary": "server1.example.com",
    "backup": "server2.example.com"
  },
  "options": {
    "timeout": 30,
    "retries": 3
  }
}
```

### Common Examples

| Policy Name | Structure | Purpose |
|-------------|-----------|---------|
| `ManagedBookmarks` | Array of objects | Pre-configured bookmarks |
| `ProxySettings` | Single object | Proxy configuration |
| `AutoSelectCertificateForUrls` | Array of objects | Certificate selection rules |
| `Cookies SessionOnlyHosts` | Array | Session-only cookie domains |

### File Format

**Property List (XML)**:
```xml
<key>ManagedBookmarks</key>
<array>
    <dict>
        <key>name</key>
        <string>Company Homepage</string>
        <key>url</key>
        <string>https://www.example.com</string>
    </dict>
</array>
```

**JSON**:
```json
{
  "ManagedBookmarks": [
    {
      "name": "Company Homepage",
      "url": "https://www.example.com"
    }
  ]
}
```

### JSON Validation Errors

Common mistakes when editing dictionary policies:

❌ **Trailing comma**:
```json
{
  "name": "Test",
  "url": "https://example.com",  ← Remove
}
```

❌ **Unquoted keys**:
```json
{name: "Test"}  ← Keys must be quoted
```

❌ **Single quotes**:
```json
{'name': 'Test'}  ← Use double quotes
```

❌ **Missing comma**:
```json
{
  "name": "Test"
  "url": "https://example.com"  ← Add comma after "Test"
}
```

❌ **Mismatched brackets**:
```json
{
  "items": [
    {"name": "Test"}
  }  ← Missing closing ]
}
```

### Validation

- Must be valid JSON syntax
- Structure must match policy requirements
- Required fields must be present
- Field types must be correct (string, boolean, integer, etc.)

### Tips

- Copy the template as a starting point
- Use a JSON validator (like JSONLint) for complex structures
- Check vendor documentation for required vs. optional fields
- Test with a single item before adding many
- Pay attention to the structure hint in BrowserConfigEditor

### Browser-Specific Dictionary Policies

#### Chrome/Edge: ManagedBookmarks
Supports folders with `children` array:
```json
[
  {
    "name": "Company Resources",
    "children": [
      {"name": "HR", "url": "https://hr.example.com"},
      {"name": "IT", "url": "https://it.example.com"}
    ]
  }
]
```

#### Chrome/Edge: ExtensionSettings
Per-extension configuration:
```json
{
  "extension_id": {
    "installation_mode": "force_installed",
    "update_url": "https://clients2.google.com/service/update2/crx"
  }
}
```

---

## Type Conversion Reference

When moving between formats:

| plist Type | JSON Type | Notes |
|------------|-----------|-------|
| `<true/>` | `true` | Boolean true |
| `<false/>` | `false` | Boolean false |
| `<integer>5</integer>` | `5` | Integer (no quotes) |
| `<real>3.14</real>` | `3.14` | Floating point |
| `<string>text</string>` | `"text"` | String (with quotes in JSON) |
| `<array>...</array>` | `[...]` | Array |
| `<dict>...</dict>` | `{...}` | Dictionary/Object |

## Testing Policy Values

After configuring policies, verify them:

1. **Export and inspect** the plist or JSON file
2. **Validate syntax**:
   ```bash
   plutil -lint file.plist
   python3 -m json.tool file.json
   ```
3. **Deploy to test system**
4. **Check browser policy page**:
   - Chrome: `chrome://policy`
   - Edge: `edge://policy`
   - Look for "OK" status and correct values
5. **Verify behavior** in browser

## Related Resources

- **[Configuring Policies](Configuring-Policies)** - How to configure policies in BrowserConfigEditor
- **[Export Formats](Export-Formats)** - Understanding exported file formats
- **[Troubleshooting](Troubleshooting)** - Fix validation and type errors

---

**Need more help with a specific policy type?** Check the vendor documentation or see [FAQ](FAQ).
