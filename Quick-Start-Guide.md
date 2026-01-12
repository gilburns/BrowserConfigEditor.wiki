# Quick Start Guide

This guide will walk you through creating your first browser policy configuration in just a few minutes.

## Prerequisites

- BrowserConfigEditor installed on your Mac
- At least one supported browser installed (Chrome, Edge, Safari, Firefox, etc.)

## Step 1: Launch BrowserConfigEditor

Open the BrowserConfigEditor application from your Applications folder or Launchpad.

![Launch Screen](screenshots/launch-screen.png)
*Screenshot placeholder: Application launch screen*

## Step 2: Select a Browser

1. Click the **"Select Browser..."** button in the toolbar
2. A browser selection dialog will appear showing all compatible browsers installed on your system
3. Select the browser you want to configure (e.g., "Google Chrome")
4. Click **"Select"**

![Browser Selection Dialog](screenshots/browser-selection.png)
*Screenshot placeholder: Browser selection dialog showing available browsers*

The application will load the browser's policy manifest and display all available policies in the left panel.

![Browser Loaded](screenshots/browser-loaded.png)
*Screenshot placeholder: Main window after browser is loaded*

## Step 3: Search for a Policy

Use the search field to quickly find policies:

1. Click in the **search field** at the top of the window
2. Type a keyword, for example: "homepage"
3. The Available Policies table will filter to show matching policies

![Search Results](screenshots/search-results.png)
*Screenshot placeholder: Search field with filtered results*

The policy count label shows how many policies match your search (e.g., "5 of 255").

## Step 4: Configure a Policy

Let's configure the browser's homepage as an example:

1. In the **Available Policies** table (left panel), find and select **"HomepageLocation"** or **"RestoreOnStartupURLs"**
2. Double-click the policy, or click the **"Add"** button
3. A configuration dialog appears

![Policy Editor](screenshots/policy-editor.png)
*Screenshot placeholder: Policy configuration dialog*

4. Enter your value (e.g., `https://www.example.com` for HomepageLocation)
5. Click **"Save"**

The policy now appears in the **Configured Policies** table (right panel).

## Step 5: Add More Policies (Optional)

Repeat Step 4 to add additional policies. Common examples:

- **BookmarkBarEnabled**: Show or hide the bookmarks bar (Boolean)
- **DefaultBrowserSettingEnabled**: Set browser as default (Boolean)
- **PasswordManagerEnabled**: Enable/disable password manager (Boolean)

![Multiple Configured Policies](screenshots/configured-policies.png)
*Screenshot placeholder: Right panel with multiple configured policies*

## Step 6: Export Your Configuration

Now export the configuration for deployment:

1. Click the **"Export..."** button in the bottom-right corner
2. Choose your export format from the dropdown:
   - **Property List (.plist)**: For macOS MDM deployment
   - **JSON (.json)**: For cross-platform or API deployment
   - **Intune XML (.xml)**: For Microsoft Intune
   - **Shell Script (.sh)**: For automated script deployment

![Export Dialog](screenshots/export-dialog.png)
*Screenshot placeholder: Save panel with format selector*

3. Choose a location and filename
4. Click **"Save"**

A success message confirms the export.

![Export Success](screenshots/export-success.png)
*Screenshot placeholder: Export success dialog*

## Step 7: Deploy Your Configuration

Depending on your export format:

### Property List (.plist) - MDM Deployment
Upload the plist file to your MDM system as a Custom Configuration Profile.

**For detailed MDM deployment instructions**:
- **[MDM Deployment Guide](MDM-Deployment)** - Complete step-by-step guides for:
  - Jamf Pro
  - Microsoft Intune (use Intune XML export instead)
  - Mosyle
  - Kandji
  - Addigy
  - SimpleMDM
  - Other MDM platforms

**Quick links**:
- [Jamf Pro Deployment](MDM-Deployment#jamf-pro)
- [Microsoft Intune Deployment](MDM-Deployment#microsoft-intune)
- [Other MDM Platforms](MDM-Deployment#other-mdm-solutions)

### JSON (.json)
Use with configuration management tools or APIs that accept JSON policy definitions.

### Intune XML (.xml)
Upload to Microsoft Intune as a macOS Custom Configuration profile using the Preference File template.
See **[Microsoft Intune Deployment Guide](MDM-Deployment#microsoft-intune)** for step-by-step instructions.

### Shell Script (.sh)
Copy the script to target machines and run with `sudo`:
```bash
sudo ./com.google.Chrome.sh
```
See **[Shell Script Deployment](Shell-Script-Deployment)** for detailed instructions.

## Next Steps

Now that you've created your first configuration, learn more about:

- **[Policy Types](Policy-Types-Reference)** - Understanding booleans, integers, arrays, and dictionaries
- **[Export Formats](Export-Formats)** - Detailed guide to each export format
- **[Importing Configurations](Importing-Configurations)** - Load and edit existing policies

## Tips

- **Double-click to edit**: In the Configured Policies table, double-click any policy to edit its value
- **Remove policies**: Select a policy in the Configured Policies table and click **"Remove"**
- **Clear search**: Click the ✕ in the search field to show all policies again
- **Browser info**: Hover over the browser icon to see the full path to the browser app

---

**Need Help?** See the [Troubleshooting](Troubleshooting) page or [FAQ](FAQ).
