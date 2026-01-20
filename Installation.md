# Installation

This guide covers installing BrowserConfigEditor on your Mac.

## System Requirements

Before installing, ensure your Mac meets these requirements:

- **macOS**: 15.5 or later
- **Architecture**: Apple Silicon or Intel
- **Disk Space**: ~10 MB
- **Browsers**: At least one supported browser installed (Chrome, Edge, Safari, Firefox, etc.)

## Download

### GitHub Releases

1. Visit the [Releases page](https://github.com/gilburns/BrowserConfigEditor/releases)
2. Download the latest `BrowserConfigEditor .zip` or `.dmg` file
3. Choose the appropriate version for your Mac

## Installation Steps

### Installing from ZIP

1. **Download** the `.zip` file from GitHub Releases
2. **Unzip** the file (usually automatic on macOS)
3. **Drag** `BrowserConfigEditor.app` to your `/Applications/` folder

![Installation from ZIP](screenshots/installation-drag-to-applications.png)

### Installing from DMG

1. **Download** the `.dmg` file from GitHub Releases
2. **Double-click** to mount the disk image
3. **Drag** `BrowserConfigEditor.app` to the Applications folder shortcut
4. **Eject** the disk image

![Installation from DMG](screenshots/installation-dmg.png)


## Verifying Installation

After installation, verify BrowserConfigEditor is working:

1. **Launch** the application from `/Applications/`
2. The main window should appear
3. Click **"Select Browser..."** to test browser discovery

If the application launches successfully and shows the browser selection dialog, installation is complete!

## Troubleshooting Installation

### "App is damaged and can't be opened"

**Cause**: Gatekeeper quarantine attribute

**Solution**:
```bash
xattr -cr /Applications/BrowserConfigEditor.app
```

Then launch normally.

### App won't launch / crashes immediately

**Possible causes**:
- macOS version too old (requires 15.5+)
- Corrupted download
- Insufficient permissions

**Solutions**:

1. **Check macOS version**:
   ```bash
   sw_vers
   ```
   Must be 15.5 or later

2. **Re-download** the app (file may have been corrupted)

3. **Check Console.app** for crash logs:
   - Open Console.app
   - Filter for "BrowserConfigEditor"
   - Look for error messages

4. **Reinstall**:
   ```bash
   # Remove the app
   rm -rf /Applications/BrowserConfigEditor.app

   # Re-download and install
   ```

### "No permission to access Applications folder"

**Cause**: User account doesn't have permission to write to `/Applications/`

**Solution**: Copy to user Applications folder instead:
```bash
cp -R BrowserConfigEditor.app ~/Applications/
```


## Updating

To update to a newer version:

1. **Download** the latest release
2. **Quit** BrowserConfigEditor if it's running
3. **Replace** the old app in `/Applications/` with the new version
4. **Launch** the updated app

**Note**: Your configurations are stored separately and won't be affected by updates.

## Uninstalling

To completely remove BrowserConfigEditor:

1. **Quit** the application
2. **Delete** from Applications:
   ```bash
   rm -rf /Applications/BrowserConfigEditor.app
   ```

3. **Optional**: Remove preferences:
   ```bash
   defaults delete com.gilburns.BrowserConfigEditor
   rm -rf ~/Library/Preferences/com.gilburns.BrowserConfigEditor.plist
   ```

**Note**: This doesn't remove any exported policy files you've created.

## Next Steps

Now that BrowserConfigEditor is installed:

1. **[Quick Start Guide](Quick-Start-Guide)** - Create your first browser policy configuration in 5 minutes
2. **[Understanding Browser Policies](Understanding-Browser-Policies)** - Learn what browser policies are
3. **[Loading Browser Manifests](Loading-Browser-Manifests)** - Select a browser to configure

---

**Need Help?** See [Troubleshooting](Troubleshooting) or [FAQ](FAQ) for common questions.
