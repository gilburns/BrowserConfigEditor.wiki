# Configuring Policies

This guide covers how to add, edit, and remove browser policies using BrowserConfigEditor.

## The Two-Panel Interface

BrowserConfigEditor uses a split-panel interface:

![Two Panel Interface](screenshots/two-panel-interface.png)
*Screenshot placeholder: Main window showing both panels*

- **Left Panel**: Available Policies - all policies defined in the browser's manifest
- **Right Panel**: Configured Policies - policies you've added and configured

## Searching for Policies

With hundreds of available policies, search is essential for finding what you need.

### Using the Search Field

1. Click in the **search field** at the top of the window
2. Type your search term (e.g., "password", "extension", "homepage")
3. The Available Policies table filters in real-time

![Search Example](screenshots/search-filtering.png)
*Screenshot placeholder: Search field with filtered results*

### What Gets Searched

Search looks through:
- **Policy name** (e.g., `PasswordManagerEnabled`)
- **Policy title** (e.g., "Enable the password manager")
- **Policy description** (e.g., "Controls whether users can save passwords...")

### Search Tips

- Search is **case-insensitive** ("password" finds "PasswordManager")
- Partial matches work ("pass" finds "PasswordManagerEnabled")
- Use specific terms for better results ("bookmark" instead of "feature")
- Clear search by clicking the ✕ in the search field

### Policy Count Indicator

The policy count label shows:
- **While searching**: "10 of 255" (10 matching out of 255 total)
- **No search**: Total count only

## Adding a Policy

There are two ways to add a policy to your configuration:

### Method 1: Double-Click

1. Find the policy in the Available Policies table
2. **Double-click** the policy row
3. The configuration dialog opens

### Method 2: Select and Add

1. **Single-click** to select a policy in the Available Policies table
2. Click the **"Add"** button (becomes enabled when a policy is selected)
3. The configuration dialog opens

![Add Button](screenshots/add-button-enabled.png)
*Screenshot placeholder: Add button in enabled state*

## Configuring Policy Values

When you add a policy, a configuration dialog appears. The type of input depends on the policy's data type.

### Boolean Policies

For true/false settings, you'll see a checkbox.

![Boolean Policy Editor](screenshots/boolean-editor.png)
*Screenshot placeholder: Boolean policy configuration dialog*

**Example**: `BookmarkBarEnabled`
- ☑ Checked = true (show bookmarks bar)
- ☐ Unchecked = false (hide bookmarks bar)

### Integer Policies

For numeric values, you'll see either a popup menu or text field.

#### With Predefined Values (Range List)

![Integer Popup](screenshots/integer-popup.png)
*Screenshot placeholder: Integer policy with popup menu*

**Example**: `DefaultCookiesSetting`
- Popup shows: "1 - Allow cookies", "2 - Block cookies", etc.

#### Without Predefined Values

![Integer Text Field](screenshots/integer-text-field.png)
*Screenshot placeholder: Integer policy with text input*

Enter a numeric value directly. Invalid numbers will be rejected.

### String Policies

For text values, you'll see a text field.

![String Policy Editor](screenshots/string-editor.png)
*Screenshot placeholder: String policy configuration dialog*

**Example**: `HomepageLocation`
- Enter a URL like `https://www.example.com`

### Array Policies

For list-based policies, BrowserConfigEditor provides a specialized array editor.

![Array Policy Editor](screenshots/array-editor.png)
*Screenshot placeholder: Array policy editor with add/remove buttons*

**Features**:
- **Add items**: Click the **+** button
- **Remove items**: Select item and click the **-** button
- **Edit items**: Double-click or modify values directly in the table
- **Reorder**: Drag rows to reorder (if supported)

**Example**: `RestoreOnStartupURLs`
- Add multiple URLs that open when the browser starts
- Each row is one URL

#### Array Item Types

Arrays can contain:
- **Strings**: Text values (URLs, paths)
- **Integers**: Numeric values
- **Booleans**: True/false checkboxes
- **Objects**: Structured data (see dictionary policies)

### Dictionary Policies

For complex structured data, you'll see a JSON editor with hints.

![Dictionary Policy Editor](screenshots/dictionary-editor.png)
*Screenshot placeholder: Dictionary policy JSON editor*

**Features**:
- **Structure hint**: Label explains expected format (e.g., "JSON Array of Objects")
- **Template**: Pre-populated with example structure
- **Validation**: JSON is validated before saving
- **Error messages**: Shows specific parsing errors if JSON is invalid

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
  }
]
```

#### Dictionary Validation

If you enter invalid JSON:
1. An error dialog appears with the specific problem
2. The dialog provides hints for common issues
3. You can fix and try again, or cancel

![JSON Validation Error](screenshots/json-validation-error.png)
*Screenshot placeholder: JSON validation error dialog*

## Policy Documentation

Each policy configuration dialog includes a link to vendor documentation.

![Documentation Link](screenshots/documentation-link.png)
*Screenshot placeholder: Policy editor with documentation link*

Click the documentation URL to open the vendor's policy reference in your browser:
- **Chrome**: Opens Chrome Enterprise Policies documentation
- **Edge**: Opens Microsoft Edge policy documentation
- **Firefox**: Opens Mozilla policy templates
- **Safari**: Documentation may be limited

## Editing Configured Policies

Once a policy is in the Configured Policies table (right panel), you can edit it:

1. **Double-click** the policy in the Configured Policies table
2. The configuration dialog reopens with the current value
3. Modify the value
4. Click **"Save"**

![Edit Configured Policy](screenshots/edit-configured-policy.png)
*Screenshot placeholder: Editing an existing configured policy*

## Removing Policies

To remove a policy from your configuration:

1. Select the policy in the **Configured Policies** table
2. Click the **"Remove"** button (bottom of right panel)
3. A confirmation dialog appears showing the policy name

![Remove Confirmation](screenshots/remove-confirmation.png)
*Screenshot placeholder: Remove policy confirmation dialog*

4. Click **"Remove"** to confirm, or **"Cancel"** to keep it

**Note**: The policy returns to the Available Policies list and can be added again later.

## Button States

Buttons are only enabled when actions are valid:

| Button | Enabled When |
|--------|--------------|
| **Add** | A policy is selected in Available Policies table |
| **Remove** | A policy is selected in Configured Policies table |
| **Export** | At least one policy is configured |
| **Import** | A browser is loaded |

![Button States](screenshots/button-states.png)
*Screenshot placeholder: Buttons in various states*

## Working with Multiple Policies

### Typical Workflow

1. Search for a policy
2. Add and configure it
3. Clear search (click ✕)
4. Search for next policy
5. Repeat until all desired policies are configured
6. Export the configuration

### Reviewing Your Configuration

To review all configured policies:
- Look at the **Configured Policies** table (right panel)
- Each row shows:
  - Policy name
  - Current value (truncated if long)
- Double-click any policy to see its full value

## Policy Value Display

Values in the Configured Policies table are shown differently based on type:

- **Boolean**: "true" or "false"
- **Integer**: The number (e.g., "1")
- **String**: The text value (e.g., "https://www.example.com")
- **Array**: Number of items (e.g., "[3 items]") or first few values
- **Dictionary**: "[Dictionary]" or "{...}" (double-click to see full value)

## Tips for Efficient Configuration

1. **Use specific searches**: "homepage" finds fewer policies than "page"
2. **Read descriptions**: Policy titles can be ambiguous; read the full description
3. **Check documentation**: When unsure, click the documentation link
4. **Test values**: Start with a small test configuration before deploying widely
5. **Save frequently**: Export your configuration periodically as backups

## Common Policies Quick Reference

Here are some frequently configured policies:

| Policy Name | Purpose | Type |
|-------------|---------|------|
| `HomepageLocation` | Set homepage URL | String |
| `BookmarkBarEnabled` | Show/hide bookmark bar | Boolean |
| `RestoreOnStartupURLs` | URLs to open on startup | Array |
| `DefaultBrowserSettingEnabled` | Allow setting as default browser | Boolean |
| `PasswordManagerEnabled` | Enable password manager | Boolean |
| `ManagedBookmarks` | Add bookmarks users can't remove | Dictionary |
| `ExtensionInstallForcelist` | Force-install extensions | Array |
| `URLBlocklist` | Block specific URLs | Array |

## Next Steps

After configuring policies:
- **[Export Formats](Export-Formats)** - Choose the right export format for your deployment
- **[Importing Configurations](Importing-Configurations)** - Load existing configurations to edit them

---

**Need Help?** See [Policy Types Reference](Policy-Types-Reference) for detailed information about each type, or check [Troubleshooting](Troubleshooting).
