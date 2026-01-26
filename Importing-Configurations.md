# Importing Configurations

BrowserConfigEditor can import existing browser policy configurations, allowing you to edit and update previously created policies. This guide covers importing plist and JSON files.

## Supported Import Formats

- **Property List (.plist)**: XML-based plist files
- **JSON (.json)**: JSON-formatted policy files

**Note**: Intune XML and Shell Script formats **cannot** be imported directly. Convert them to plist or JSON first if needed.

## When to Import

Common scenarios for importing:
- **Edit existing policies**: Load a previously exported configuration to make changes
- **Migrate from another tool**: Import policies created elsewhere
- **Version management**: Load different versions of configurations
- **Template reuse**: Start with a base configuration and customize it

## Importing a Configuration

### Step 1: Load the Browser

Before importing, you must load the browser manifest:

1. Click **"Select Browser..."**
2. Choose the browser matching your import file
3. Wait for the manifest to load

![Browser Selection](screenshots/import-browser-selection.png)

**Important**: The browser should ideally match the configuration file. But, since most keys across Chromium browsers are the same, you can generally re-use files, but be aware some keys may not do anything if they are for a specific browser. For example:
- Import `com.google.Chrome.plist` → Load Chrome browser
- Import `com.microsoft.Edge.json` → Load Edge browser

The Import button remains **disabled** until a browser is loaded.

### Step 2: Click Import

Click the **"Import..."** button in the bottom-right area of the window.

![Import Button](screenshots/import-button.png)

### Step 3: Select Configuration File

An open dialog appears. Navigate to your configuration file:

![Import File Picker](screenshots/import-file-picker.png)

- Supported types: `.plist` and `.json` files
- Select the file and click **"Open"**

### Step 4: Review Imported Policies

BrowserConfigEditor will:
1. **Clear existing policies** (warns you first if policies are configured)
2. Parse the import file
3. Validate each policy against the loaded browser manifest
4. Populate the Configured Policies table

![Imported Policies](screenshots/imported-policies-table.png)

### Step 5: Modify and Re-Export

After importing:
- Edit any policy by double-clicking it
- Add new policies from the Available Policies table
- Remove unwanted policies
- Export in any format when done

## Import Behavior

### Policy Validation

During import, each policy is validated:

✅ **Valid Policies**: Imported and added to Configured Policies table  
⚠️ **Unknown Policies**: Policies not in the manifest are **skipped** (see warnings)  
❌ **Invalid Values**: Type mismatches may cause import errors  

### Clearing Existing Configuration

**Important**: Importing asks if you want to clear the current configuration first, or merge the import with existing keys.

If you have keys configured:

![Import Warning](screenshots/import-warning.png)
Click:
- **"Replace All"**: Remove current configuration and load the file
- **"Merge"**: Keep all currently configured keys and load the file 
- **"Cancel"**: Keep current configuration and do not import the file

### Policy Name Matching

Policies are matched by their **exact name** (key):
- `HomepageLocation` must match exactly
- Case-sensitive
- Extra policies in the import file (not in the manifest) are ignored

## Importing Different Formats

### Property List (.plist)

Plist files are imported using Apple's PropertyListSerialization:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
    <key>HomepageLocation</key>
    <string>https://www.example.com</string>
    <key>BookmarkBarEnabled</key>
    <true/>
</dict>
</plist>
```

✅ Automatically detects XML or binary plist format  
✅ Validates plist structure before importing  

### JSON (.json)

JSON files are parsed using JSONSerialization:

```json
{
  "HomepageLocation": "https://www.example.com",
  "BookmarkBarEnabled": true
}
```

✅ Must be valid JSON syntax  
✅ Pretty-printed or minified both work  

## Troubleshooting Imports

### "Invalid plist format" Error

**Cause**: The plist file is malformed or corrupted.

**Solution**:
1. Validate the plist:
   ```bash
   plutil -lint config.plist
   ```
2. Check for XML syntax errors
3. Try exporting again from the original source

### "Invalid JSON format" Error

**Cause**: JSON syntax errors in the file.

**Solution**:
1. Validate JSON syntax:
   ```bash
   python3 -m json.tool config.json
   ```
2. Common issues:
   - Missing or extra commas
   - Unquoted keys
   - Trailing commas in arrays/objects
3. Use a JSON validator or editor

### Policies Not Appearing After Import

**Possible Causes**:
1. **Wrong browser loaded**: Policy names don't match the manifest
2. **Policy names misspelled**: Check exact spelling and case
3. **Policies deprecated**: Older policy names may no longer exist

**Solution**:
- Verify browser selection matches the import file
- Check browser console/logs for skipped policies
- Review policy names in the import file vs. Available Policies table

### Import Button Disabled

**Cause**: No browser manifest loaded.

**Solution**: Click "Select Browser..." and load a browser first.

### Values Look Different

**Expected Behavior**: Some policy values may display differently:
- Arrays show item count or truncated preview
- Dictionaries show "{...}" or "Dictionary"
- Long strings are truncated

Double-click any policy to see its full value.

## Advanced Import Scenarios

### Importing from MDM Export

If you have a plist exported from your MDM:

1. Ensure it contains **only** browser policy keys (no MDM metadata)
2. The domain should match the browser bundle ID
3. Remove any MDM-specific wrapper keys before import

### Migrating Between Browsers

**Chrome to Edge** (or similar Chromium browsers):
1. Export from Chrome configuration as JSON
2. Manually edit JSON to change incompatible policy names (rare)
3. Load Edge browser in BrowserConfigEditor
4. Import the JSON file
5. Review and fix any missing/incompatible policies

**Note**: Most Chromium browsers share policy names, but some policies are browser-specific.

### Merging Configurations

To combine multiple configuration files:
1. Import first configuration
2. Manually note policies and values
3. Import second configuration (clears first)
4. Manually re-add policies from first configuration
5. Export combined result

**Alternative**: Manually merge JSON files with a text editor before importing.

### Version Control Workflow

1. Export configurations as JSON
2. Commit JSON files to Git repository
3. Make changes in BrowserConfigEditor
4. Import base configuration from Git
5. Apply modifications
6. Export and commit updated JSON

## Import vs. Load Browser

Don't confuse these actions:

| Action | Purpose | Button |
|--------|---------|--------|
| **Load Browser** | Load policy manifest from browser | "Select Browser..." |
| **Import Configuration** | Load previously saved policy values | "Import..." |

You must **load the browser first**, then you can import configurations.

## Best Practices

1. **Backup Before Import**: Save current configuration before importing if needed
2. **Match Browser**: Always load the correct browser before importing
3. **Validate Files**: Check plist/JSON syntax before importing
4. **Test After Import**: Review imported policies before re-deploying
5. **Use JSON for Version Control**: JSON is more Git-friendly than plist

## Next Steps

After importing:
- **[Configuring Policies](Configuring-Policies)** - Edit the imported policies
- **[Export Formats](Export-Formats)** - Re-export in any supported format
- **[Policy Types Reference](Policy-Types-Reference)** - Understand policy value formats

---

**Need Help?** See [Troubleshooting](Troubleshooting) for import issues or [FAQ](FAQ) for common questions.
