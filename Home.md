# BrowserConfigEditor Wiki


<p align="left">
  <img src="screenshots/BEC-iOS-Default-1024x1024@1x.png" alt="BrowserConfigEditor Icon" width="256" height="256">
</p>


Welcome to the BrowserConfigEditor documentation! This guide will help you create and manage browser policy configurations for macOS deployments.

## What is BrowserConfigEditor?

BrowserConfigEditor is a macOS application that simplifies the creation and editing of browser policy configurations (MDM/management plists) for enterprise browser deployments. Instead of manually editing property list files, you can use a graphical interface to configure browser policies and export them in various formats for deployment.

![BrowserConfigEditor Main Window](screenshots/main-window.png)

## Key Features

- **Visual Policy Configuration**: Browse and configure browser policies through an intuitive GUI
- **Multi-Browser Support**: Works with Chrome, Edge, Safari, Firefox, and other Chromium-based browsers
- **Multiple Export Formats**: Export as plist, JSON, Intune XML, or shell scripts
- **Import Existing Configurations**: Load and edit existing policy files
- **Search & Filter**: Quickly find policies by name, title, or description
- **Built-in Documentation**: Access vendor documentation directly from the app

## Supported Browsers

- [Google Chrome](https://chromeenterprise.google/download)
- [Microsoft Edge](https://www.microsoft.com/en-us/edge/download)
- [Apple Safari](https://www.apple.com/safari/)
- [Mozilla Firefox](https://www.firefox.com/en-US/landing/get/)*
- [Brave Browser](https://brave.com/download/)
- [Opera](https://www.opera.com/download)
- [Vivaldi](https://vivaldi.com/download/)
- And other Chromium-based browsers**

\* Firefox manifest is provided by **BrowserConfigEditor** (not bundled with Firefox)
\** Some Chromium browsers without manifests (Arc, Maxthon, ChatGPT Atlas) can use Chrome's manifest - see [Loading Browser Manifests](Loading-Browser-Manifests#browsers-without-bundled-manifests)

## Getting Started

New to BrowserConfigEditor? Start here:

1. **[Installation](Installation)** - Download and install the application
2. **[Quick Start Guide](Quick-Start-Guide)** - Configure your first browser policy in 5 minutes
3. **[Understanding Browser Policies](Understanding-Browser-Policies)** - Learn what browser policies are and how they work

## Documentation Pages

### Essential Guides
- **[Loading Browser Manifests](Loading-Browser-Manifests)** - How to select and load browser policy definitions
- **[Configuring Policies](Configuring-Policies)** - Add, edit, and remove policy settings
- **[Export Formats](Export-Formats)** - Understanding the different export options
- **[Importing Configurations](Importing-Configurations)** - Load existing policy files

### Deployment
- **[MDM Deployment Guide](MDM-Deployment)** - Complete guides for Jamf, Intune, Mosyle, Kandji, and other platforms
- **[Shell Script Deployment](Shell-Script-Deployment)** - Alternative deployment using executable scripts

### Advanced Topics
- **[Policy Types Reference](Policy-Types-Reference)** - Understanding different policy data types

### Reference
- **[Supported Browsers](Supported-Browsers)** - Complete browser compatibility list with manifest information
- **[Troubleshooting](Troubleshooting)** - Common issues and solutions
- **[FAQ](FAQ)** - Frequently asked questions

### Contributing
- **[Contributing to BrowserConfigEditor](Contributing)** - Help improve the project

## System Requirements

- **macOS**: 15.5 or later
- **Architecture**: Apple Silicon or Intel
- **Browsers**: Installed browsers you want to configure (for manifest access)

## Quick Links

- [GitHub Repository](https://github.com/gilburns/BrowserConfigEditor)
- [Report an Issue](https://github.com/gilburns/BrowserConfigEditor/issues)
- [Download Latest Release](https://github.com/gilburns/BrowserConfigEditor/releases)

## About This Documentation

This wiki is designed for MDM administrators and IT professionals who manage browser deployments in enterprise environments. The documentation focuses on practical usage of BrowserConfigEditor, not on developing or modifying the application itself.

If you're looking to contribute to the codebase, see the [Contributing](Contributing) page.

---

**Last Updated**: January 2026
