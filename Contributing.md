# Contributing to BrowserConfigEditor

Thank you for your interest in contributing to BrowserConfigEditor! This page explains how you can help improve the project.

## Ways to Contribute

You don't need to be a developer to contribute! There are many ways to help:

### 1. Report Bugs

Found a bug? Help us fix it:

1. **Search existing issues** first: [GitHub Issues](https://github.com/gilburns/BrowserConfigEditor/issues)
2. If it hasn't been reported, **create a new issue**
3. Include:
   - Clear description of the problem
   - Steps to reproduce
   - Expected vs. actual behavior
   - macOS version
   - BrowserConfigEditor version
   - Browser being configured (name and version)
   - Screenshots if applicable
   - Relevant error messages or console logs

**Example Bug Report**:
```
Title: Export fails when policy name contains special characters

Description:
When exporting a configuration that includes the "File://URL protocol"
policy, the export fails with error "Invalid filename".

Steps to Reproduce:
1. Load Chrome browser
2. Add policy "File://URL protocol"
3. Set value to "Enabled"
4. Click Export > Property List
5. Choose save location
6. Click Save

Expected: File saves successfully
Actual: Error dialog appears

Environment:
- macOS: 15.5.1
- BrowserConfigEditor: 1.0
- Browser: Chrome 120.0.6099.109
- Screenshot attached
```

### 2. Request Features

Have an idea for improvement?

1. **Search existing feature requests**
2. If not already requested, **create a new issue** with label "enhancement"
3. Describe:
   - What you want to do
   - Why it would be useful
   - How you currently work around the limitation
   - Any relevant examples or mockups

**Example Feature Request**:
```
Title: Add ability to export policy documentation with configuration

Description:
It would be helpful to export a human-readable document alongside
the plist that explains what each policy does and why it's set.

Use Case:
When handing off configurations to other admins, they need context
about why policies were chosen.

Proposed Solution:
Add "Export with Documentation" option that creates a Markdown or
PDF file listing each policy with its description and rationale.

Current Workaround:
Manually documenting in a separate file.
```

### 3. Improve Documentation

Help make the documentation clearer:

- **Fix typos or errors** in the wiki
- **Add missing information** you wish had been documented
- **Create tutorials** or guides for specific use cases
- **Add screenshots** to existing wiki pages
- **Translate** documentation to other languages

To contribute to the wiki:
1. Fork the repository
2. Update wiki markdown files in the `Wiki/` directory
3. Submit a pull request

### 4. Test Beta Versions

Help test new features before release:

1. Watch the repository for announcements of beta releases
2. Install and test new versions
3. Report any issues found
4. Provide feedback on new features

### 5. Share Your Experience

Help others learn to use BrowserConfigEditor:

- Write blog posts about using BrowserConfigEditor
- Create video tutorials
- Share tips in MacAdmins communities
- Answer questions in discussions or forums
- Present at user group meetings

### 6. Contribute Code

If you're a developer, you can contribute code:

- Fix bugs
- Implement new features
- Improve performance
- Enhance UI/UX
- Add tests
- Refactor code

See **Development Guidelines** below.

## Development Guidelines

### Prerequisites

- macOS 15.5 or later
- Xcode 15 or later
- Swift 5.0+
- Git

### Getting Started

1. **Fork the repository**:
   ```bash
   # Click Fork on GitHub, then clone your fork
   git clone https://github.com/YOUR-USERNAME/BrowserConfigEditor.git
   cd BrowserConfigEditor
   ```

2. **Open in Xcode**:
   ```bash
   open BrowserConfigEditor.xcodeproj
   ```

3. **Build and run**:
   - Select BrowserConfigEditor scheme
   - Click Run (⌘+R)

### Project Structure

```
BrowserConfigEditor/
├── BrowserConfigEditor/
│   ├── AppDelegate.swift          # App lifecycle
│   ├── ViewController.swift        # Main UI controller
│   ├── Models/                     # Data models
│   │   ├── ManifestModel.swift
│   │   ├── PolicyModel.swift
│   │   └── ConfigurationModel.swift
│   ├── Services/                   # Business logic
│   │   ├── ManifestParser.swift
│   │   └── LocalizationLoader.swift
│   └── Views/                      # UI components
│       ├── ArrayEditorView.swift
│       ├── ExportFormat.swift
│       └── FormatPopupHandler.swift
├── Wiki/                           # Documentation
└── README.md
```

### Architecture Overview

BrowserConfigEditor follows the Model-View-Controller pattern:

- **Models**: Value types representing browser manifests, policies, and user configurations
- **Services**: Stateless classes for parsing manifests and loading localizations
- **View Controller**: Main UI coordination and user interaction
- **Views**: Custom UI components for specialized editing

See `CLAUDE.md` in the repository for detailed architecture documentation.

### Code Style

- Follow Swift API Design Guidelines
- Use meaningful variable and function names
- Comment complex logic
- Keep functions focused and concise
- Use SwiftLint if available (configuration not yet included in project)

### Making Changes

1. **Create a branch**:
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/bug-description
   ```

2. **Make your changes**:
   - Write clean, well-documented code
   - Test thoroughly
   - Update documentation if needed

3. **Commit your changes**:
   ```bash
   git add .
   git commit -m "Description of changes"
   ```

   Use clear commit messages:
   - ✅ "Add support for Safari binary plist localization"
   - ✅ "Fix crash when removing last configured policy"
   - ❌ "Fix bug"
   - ❌ "Update code"

4. **Push to your fork**:
   ```bash
   git push origin feature/your-feature-name
   ```

5. **Create a Pull Request**:
   - Go to GitHub
   - Click "New Pull Request"
   - Describe your changes
   - Reference any related issues

### Pull Request Guidelines

Good pull requests:

- **Focused**: Address one issue or feature per PR
- **Tested**: Verify changes work as expected
- **Documented**: Update README or wiki if needed
- **Clean**: No unrelated changes or debugging code
- **Described**: Explain what and why in the PR description

**Example PR Description**:
```
## Summary
Adds support for importing Shell Script (.sh) files by extracting
the embedded plist content.

## Changes
- Added `importFromShellScript()` method to ConfigurationModel
- Updated import file picker to allow .sh files
- Added extraction logic to parse plist from HEREDOC

## Testing
- Tested with exported .sh files from various configurations
- Verified error handling for malformed scripts
- Confirmed imported policies match original configuration

Fixes #42
```

### Testing Your Changes

Before submitting:

1. **Build successfully**: No compiler errors or warnings
2. **Manual testing**:
   - Test the specific feature you changed
   - Test related features that might be affected
   - Try edge cases and error conditions
3. **Browser testing**: If relevant, test with Chrome, Edge, Safari, Firefox
4. **Export testing**: Verify all export formats still work
5. **Import testing**: Verify import functionality

### Documentation

If your changes affect user-facing features:

- Update relevant wiki pages
- Add screenshots for UI changes
- Update `CLAUDE.md` if architecture changes
- Update README if necessary

## Code of Conduct

Be respectful and constructive:

- **Be kind**: Treat others with respect
- **Be constructive**: Provide actionable feedback
- **Be inclusive**: Welcome all contributors
- **Be patient**: Remember everyone is volunteering their time

## Recognition

Contributors are recognized in:
- GitHub Contributors page
- Release notes for significant contributions
- README acknowledgments

## Questions?

Not sure about something?

- **Ask in an issue** before starting work on major features
- **Review existing code** to understand patterns
- **Check existing issues** to see if your question has been answered

## License

By contributing, you agree that your contributions will be licensed under the MIT License, the same license as the project. See the [LICENSE](https://github.com/gilburns/BrowserConfigEditor/blob/main/LICENSE) file in the repository for details.

---

**Ready to contribute?** Check out the [open issues](https://github.com/gilburns/BrowserConfigEditor/issues)!

Thank you for helping make BrowserConfigEditor better! 🎉
