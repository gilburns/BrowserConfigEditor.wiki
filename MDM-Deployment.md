# MDM Deployment Guide

This guide provides step-by-step instructions for deploying browser policies created with BrowserConfigEditor to major Mobile Device Management (MDM) platforms.

## Overview

BrowserConfigEditor exports configurations that can be deployed through any MDM solution that supports macOS Configuration Profiles. This page covers:

- **Jamf Pro** - Most popular enterprise Mac management
- **Microsoft Intune** - Microsoft's cross-platform MDM
- **Mosyle** - Popular education and business MDM
- **Kandji** - Modern Apple device management
- **Addigy** - Cloud-based Mac management
- **SimpleMDM** - Streamlined Mac/iOS management
- **Other MDM Solutions** - General guidance

## Before You Begin

### Export Format by MDM

| MDM Platform | Recommended Export Format | Alternative |
|-------------|---------------------------|-------------|
| **Jamf Pro** | Property List (.plist) | - |
| **Microsoft Intune** | Intune XML (.xml) | - |
| **Mosyle** | Property List (.plist) | JSON (.json) |
| **Kandji** | Property List (.plist) | JSON (.json) |
| **Addigy** | Property List (.plist) | - |
| **SimpleMDM** | Property List (.plist) | - |

### Required Information

Before deploying, you'll need:
- **Exported configuration file** from BrowserConfigEditor
- **Browser bundle identifier** (domain):
  - Chrome: `com.google.Chrome`
  - Edge: `com.microsoft.edgemac`
  - Safari: `com.apple.Safari`
  - Firefox: `org.mozilla.firefox`
  - See [Supported Browsers](Supported-Browsers) for complete list

---

## Jamf Pro

### Step-by-Step Deployment

1. **Export from BrowserConfigEditor**:
   - Click **Export...**
   - Select **Property List (.plist)** format
   - Save the file (e.g., `com.google.Chrome.plist`)

![Export Plist](screenshots/mdm-export-plist-jamf.png)
*Screenshot placeholder: Exporting plist for Jamf*

2. **Log in to Jamf Pro**:
   - Navigate to **Computers** → **Configuration Profiles**

3. **Create New Profile**:
   - Click **+ New**
   - Enter a descriptive name (e.g., "Chrome Browser Policies - Standard")
   - Optionally add description and category

![Jamf New Profile](screenshots/jamf-new-profile.png)
*Screenshot placeholder: Creating new profile in Jamf*

4. **Add Application & Custom Settings Payload**:
   - In the left sidebar, scroll to **Application & Custom Settings**
   - Click **Configure**

![Jamf Payload Selection](screenshots/jamf-payload-selection.png)
*Screenshot placeholder: Selecting Application & Custom Settings*

5. **Upload Your Plist**:
   - **Source**: Select **Custom Schema**
   - **Preference Domain**: Enter the browser's bundle identifier
     - Example: `com.google.Chrome`
   - Click **Upload** button (under "Custom Schema")
   - Select your exported `.plist` file
   - Click **Upload**

![Jamf Upload Plist](screenshots/jamf-upload-plist.png)
*Screenshot placeholder: Uploading plist in Jamf*

6. **Verify Upload**:
   - The plist contents should appear in the interface
   - Review the policy keys and values to ensure correct upload

7. **Configure Scope**:
   - Click the **Scope** tab
   - Add target computers or computer groups
   - Optionally configure exclusions

![Jamf Scope](screenshots/jamf-scope-configuration.png)
*Screenshot placeholder: Scoping the profile*

8. **Save and Deploy**:
   - Click **Save**
   - The profile deploys to scoped computers at next check-in
   - Force check-in: `sudo jamf policy` on target Macs

### Jamf-Specific Notes

- **Profile Distribution**: Profiles deploy during regular check-in (default: 15 minutes)
- **Manual Trigger**: Use `sudo jamf policy` to force immediate deployment
- **Verification**: Check **System Settings** → **Privacy & Security** → **Profiles** on target Mac
- **Updates**: Edit the configuration profile and re-upload to update policies
- **Multiple Browsers**: Create separate profiles for each browser or use multiple payloads

### Official Jamf Documentation

📚 **[Deploying Custom Computer Configuration Profiles Using the Application and Custom Settings Payload](https://learn.jamf.com/en-US/bundle/technical-articles/page/Deploying_Custom_Computer_Configuration_Profiles_Using_the_Application_and_Custom_Settings_Payload.html)**

---

## Microsoft Intune

### Step-by-Step Deployment

1. **Export from BrowserConfigEditor**:
   - Click **Export...**
   - Select **Intune XML (.xml)** format
   - Save the file (e.g., `com.google.Chrome.xml`)

![Export Intune XML](screenshots/mdm-export-intune-xml.png)
*Screenshot placeholder: Exporting Intune XML*

2. **Sign in to Microsoft Endpoint Manager**:
   - Navigate to https://endpoint.microsoft.com
   - Go to **Devices** → **macOS** → **Configuration profiles**

3. **Create Profile**:
   - Click **+ Create profile**
   - **Platform**: Select **macOS**
   - **Profile type**: Select **Templates**
   - **Template name**: Select **Preference file**
   - Click **Create**

![Intune Profile Type](screenshots/intune-create-profile-preference.png)
*Screenshot placeholder: Selecting Preference file template*

4. **Configure Basics**:
   - **Name**: Enter descriptive name (e.g., "Chrome Browser Policies - Standard")
   - **Description**: Optional description
   - Click **Next**

![Intune Basics](screenshots/intune-profile-basics.png)
*Screenshot placeholder: Profile basics configuration*

5. **Configuration Settings**:
   - **Preference domain name**: Enter browser's bundle identifier
     - Example: `com.google.Chrome`
   - **Preference file**: Click **Select a file**
   - Browse and select your exported `.xml` file
   - Click **Upload**

![Intune Preference File](screenshots/intune-upload-preference-file.png)
*Screenshot placeholder: Uploading preference file in Intune*

6. **Verify Upload**:
   - Review the preference domain name matches the browser
   - Ensure file uploaded successfully

7. **Assignments**:
   - Click **Next**
   - **Included groups**: Add Azure AD device groups or user groups
   - **Excluded groups**: Optionally add exclusions
   - Click **Next**

![Intune Assignments](screenshots/intune-assignments.png)
*Screenshot placeholder: Assigning to groups*

8. **Review + Create**:
   - Review all settings
   - Click **Create**
   - Profile deploys to assigned devices

### Intune-Specific Notes

- **Deployment Timing**: Policies apply at next Intune check-in (default: 8 hours)
- **Force Sync**: On target Mac, open **Company Portal** → **Settings** → **Sync**
- **Verification**: Check **System Settings** → **Privacy & Security** → **Profiles**
- **User vs Device Groups**: Both work, but device groups recommended for consistency
- **Updates**: Edit the profile and re-upload the XML to update policies

### Official Intune Documentation

📚 **[Preference file settings for macOS devices in Microsoft Intune](https://learn.microsoft.com/en-us/intune/intune-service/configuration/preference-file-settings-macos)**

---

## Mosyle

### Step-by-Step Deployment

1. **Export from BrowserConfigEditor**:
   - Click **Export...**
   - Select **Property List (.plist)** format
   - Save the file

2. **Log in to Mosyle**:
   - Navigate to **Management** → **Profiles**

3. **Create New Profile**:
   - Click **+ New Profile**
   - Select **macOS** platform
   - Choose **Custom Settings** payload

4. **Upload Plist**:
   - **Preference Domain**: Enter browser's bundle identifier
   - Click **Upload File**
   - Select your `.plist` file
   - Verify uploaded correctly

5. **Configure Distribution**:
   - **Profile Name**: Descriptive name
   - **Distribution**: Select devices or device groups
   - **Installation**: Choose **Required** or **Optional**

6. **Save and Deploy**:
   - Click **Save**
   - Profile deploys immediately to assigned devices

### Mosyle-Specific Notes

- **Deployment**: Near-instant deployment to online devices
- **Mosyle Business vs Education**: Same process for both
- **Multiple Payloads**: Can add multiple custom settings to one profile
- **JSON Support**: Mosyle also accepts JSON format if preferred

### Mosyle Documentation

📚 **Mosyle Support**: https://support.mosyle.com

---

## Kandji

### Step-by-Step Deployment

1. **Export from BrowserConfigEditor**:
   - Click **Export...**
   - Select **Property List (.plist)** format
   - Save the file

2. **Log in to Kandji**:
   - Navigate to **Library** → **Add New**

3. **Create Custom Profile**:
   - Select **Custom Profile**
   - **Name**: Descriptive name (e.g., "Chrome Browser Policies")
   - **Category**: Choose appropriate category

4. **Upload Configuration**:
   - **Upload Preference Domain**: Select this option
   - **Bundle Identifier**: Enter browser's bundle identifier
   - Click **Choose File**
   - Select your `.plist` file
   - Click **Upload**

5. **Configure Assignment**:
   - Click **Save**
   - Navigate to **Blueprints**
   - Add the custom profile to target blueprint(s)

6. **Deploy**:
   - Devices in blueprint receive profile automatically
   - Force deployment: Click device → **Actions** → **Check In**

### Kandji-Specific Notes

- **Blueprint-Based**: Policies deploy via blueprints, not direct device assignment
- **Auto-Updates**: Devices automatically get updates when profile changes
- **Status Monitoring**: View deployment status in device details
- **Version Control**: Kandji tracks profile version history

### Kandji Documentation

📚 **Kandji Support**: https://support.kandji.io

---

## Addigy

### Step-by-Step Deployment

1. **Export from BrowserConfigEditor**:
   - Click **Export...**
   - Select **Property List (.plist)** format
   - Save the file

2. **Log in to Addigy**:
   - Navigate to **Policies & Profiles** → **Custom Profiles**

3. **Create Custom Profile**:
   - Click **+ Add Item**
   - Select **macOS Profile**
   - **Name**: Descriptive name

4. **Configure Profile**:
   - Click **Add Payload**
   - Select **Application & Custom Settings**
   - **Preference Domain**: Enter browser's bundle identifier
   - Click **Upload**
   - Select your `.plist` file

5. **Assign to Policy**:
   - Navigate to **Policies**
   - Select or create a policy
   - Add the custom profile to the policy

6. **Deploy**:
   - Assign policy to devices or smart groups
   - Devices receive profile at next check-in

### Addigy-Specific Notes

- **Policy-Based**: Profiles deploy as part of policies
- **Smart Groups**: Use for dynamic device targeting
- **GoLive Deploy**: Option for immediate deployment
- **Compliance Monitoring**: Track profile installation status

### Addigy Documentation

📚 **Addigy Support**: https://support.addigy.com

---

## SimpleMDM

### Step-by-Step Deployment

1. **Export from BrowserConfigEditor**:
   - Click **Export...**
   - Select **Property List (.plist)** format
   - Save the file

2. **Log in to SimpleMDM**:
   - Navigate to **Custom Configurations** → **macOS**

3. **Create Configuration**:
   - Click **New**
   - **Name**: Descriptive name
   - **Identifier**: Auto-generated or custom

4. **Upload Profile**:
   - **Payload Type**: Select **Custom Settings**
   - **Preference Domain**: Enter browser's bundle identifier
   - Click **Upload File**
   - Select your `.plist` file

5. **Assign Devices**:
   - Click **Assignment Groups** tab
   - Add device groups or All Devices
   - Click **Save**

6. **Deploy**:
   - Configuration deploys automatically to assigned devices
   - View status in device details

### SimpleMDM-Specific Notes

- **Assignment Groups**: Simple group-based targeting
- **No Approval Needed**: Configurations deploy immediately
- **Update Process**: Edit configuration to update policies
- **Removal**: Unassign or delete configuration to remove

### SimpleMDM Documentation

📚 **SimpleMDM Support**: https://support.simplemdm.com

---

## Other MDM Solutions

Most MDM platforms support custom configuration profiles for macOS. General process:

### Generic Deployment Steps

1. **Export** configuration from BrowserConfigEditor as **Property List (.plist)**

2. **Locate** your MDM's custom profile or configuration payload section:
   - Look for: "Custom Settings", "Application Preferences", "Custom Configuration"
   - May be under: Profiles, Configuration, Device Management, or Policies

3. **Upload** the plist file:
   - Specify the **Preference Domain** (browser bundle ID)
   - Upload the `.plist` file
   - Verify the contents appear correctly

4. **Assign** to target devices:
   - Use device groups, smart groups, or direct assignment
   - Configure any platform-specific options

5. **Deploy** and verify:
   - Save/publish the configuration
   - Check deployment status in MDM
   - Verify on target devices

### Common MDM Solutions

Additional MDM platforms that support custom macOS profiles:

- **Jamf Now** (Jamf's SMB product)
- **FileWave**
- **Workspace ONE (VMware AirWatch)**
- **MaaS360 (IBM)**
- **ManageEngine Desktop Central**
- **Hexnode**
- **Miradore**

### Finding Documentation

Search your MDM vendor's documentation for:
- "Custom configuration profile macOS"
- "Application preferences macOS"
- "Custom settings payload"
- "Preference domain"

---

## Verification & Troubleshooting

### Verify Deployment on Target Mac

1. **Check Profile Installed**:
   - Open **System Settings** → **Privacy & Security** → **Profiles**
   - Look for your configuration profile name
   - Click to view details and confirm browser bundle ID

![macOS Profiles](screenshots/macos-system-profiles.png)
*Screenshot placeholder: System Settings showing installed profiles*

2. **Check Browser Policies Applied**:
   - **Chrome**: Navigate to `chrome://policy`
   - **Edge**: Navigate to `edge://policy`
   - Look for "Status: OK" next to each policy
   - Verify policy values match your configuration

![Chrome Policy Page](screenshots/chrome-policy-page.png)
*Screenshot placeholder: chrome://policy showing managed policies*

3. **Check Managed Preferences File**:

   **Important**: MDM-deployed preferences are stored in `/Library/Managed Preferences/`, not `/Library/Preferences/`.

   ```bash
   # View deployed managed plist
   defaults read /Library/Managed\ Preferences/com.google.Chrome

   # Check specific policy
   defaults read /Library/Managed\ Preferences/com.google.Chrome HomepageLocation

   # Verify managed preferences file exists
   ls -la "/Library/Managed Preferences/com.google.Chrome.plist"
   ```

   **Note**:
   - `/Library/Managed Preferences/` = MDM-deployed (managed)
   - `/Library/Preferences/` = Manually deployed or script-deployed (unmanaged)
   - Managed preferences take precedence over unmanaged preferences

4. **Verify UI Changes**:
   - Managed settings appear grayed out in browser settings
   - May show "Managed by your organization" indicator
   - Users cannot change managed settings

### Common Deployment Issues

#### Profile Not Installing

**Cause**: MDM communication issue or incorrect scoping

**Solutions**:
- Verify device is online and checking in
- Check device is in scope/assignment
- Force MDM check-in (varies by MDM)
- Review MDM logs for errors

#### Policies Not Applying

**Cause**: Incorrect preference domain or file format

**Solutions**:
- Verify preference domain exactly matches browser bundle ID
- Ensure browser is installed on device
- Completely quit and restart browser
- Check for plist syntax errors: `plutil -lint file.plist`

#### Policies Partially Working

**Cause**: Some policies invalid for browser version

**Solutions**:
- Check browser version supports the policies
- Review browser's policy page (`chrome://policy`) for errors
- Remove incompatible policies and redeploy

#### Profile Shows as "Unverified"

**Cause**: Profile not signed or trust issue

**Solution**: This is normal for custom profiles; doesn't affect functionality

### Testing Before Wide Deployment

**Best Practice**:

1. **Create test configuration** with 1-2 simple policies (e.g., homepage)
2. **Deploy to test device** or test group
3. **Verify functionality** thoroughly
4. **Expand to full configuration**
5. **Deploy to pilot group** (10-20 users)
6. **Monitor for issues** for 1-2 weeks
7. **Deploy organization-wide**

---

## Updating Deployed Policies

When you need to change policies:

1. **Import existing configuration** into BrowserConfigEditor
   - Or start fresh with new policies

2. **Make changes**:
   - Add new policies
   - Modify existing values
   - Remove unwanted policies

3. **Export** in same format as original deployment

4. **Update MDM profile**:
   - **Jamf**: Edit profile → Re-upload plist
   - **Intune**: Edit profile → Re-upload XML
   - **Others**: Edit configuration → Re-upload file

5. **Save** changes in MDM

6. **Devices update** at next check-in
   - Or force update via MDM command

7. **Verify** on test devices before wide deployment

**Note**: Most MDMs update existing profiles rather than creating duplicates. Users typically don't need to approve profile updates.

---

## Security Considerations

### Profile Signing

- **Most MDMs** automatically sign profiles with their certificate
- **Unsigned profiles** show as "Unverified" but still work
- **Manual signing** (for shell scripts or manual deployment):
  ```bash
  # Sign profile (requires certificate)
  security cms -S -N "Certificate Name" -i profile.mobileconfig -o signed.mobileconfig
  ```

### User Visibility

- **Managed profiles** are visible to users in System Settings
- **Profile removal**: Users cannot remove MDM-installed profiles without admin credentials
- **Transparency**: Users can view managed settings in browser policy pages

### Privacy

- **No data collection**: Policies are configuration only
- **Browser policies** don't send data to MDM (unless browser-specific telemetry policies)
- **Audit**: Document which policies are set and why

---

## Best Practices

1. **Descriptive Names**: Use clear profile names (e.g., "Chrome - Security Policies - v2.0")
2. **Version Control**: Keep exported files in version control (Git)
3. **Documentation**: Maintain notes on why each policy is set
4. **Test First**: Always test on limited devices before wide deployment
5. **Monitor Impact**: Watch for helpdesk tickets after deployment
6. **Regular Reviews**: Quarterly review if policies still needed/appropriate
7. **Browser Updates**: Check for new relevant policies after browser updates
8. **Separate Profiles**: Consider separate profiles for security vs. UX policies
9. **Backup Configs**: Keep backups of exported plist/XML files
10. **Communication**: Inform users about major policy changes

---

## Related Pages

- **[Export Formats](Export-Formats)** - Understanding export formats
- **[Quick Start Guide](Quick-Start-Guide)** - Your first configuration
- **[Troubleshooting](Troubleshooting)** - Fix deployment issues
- **[Shell Script Deployment](Shell-Script-Deployment)** - Alternative to MDM

---

**Need help with your specific MDM?** Check vendor documentation or [open an issue](https://github.com/gilburns/BrowserConfigEditor/issues) for guidance.
