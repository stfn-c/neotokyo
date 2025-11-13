# Contributing to NeoTokyo Theme

Thank you for your interest in contributing to the NeoTokyo theme! This document provides guidelines and information for contributors.

## Ways to Contribute

### Reporting Issues

If you encounter any problems with the theme, please [open an issue](https://github.com/stfn-c/neotokyo/issues) with:

- A clear, descriptive title
- Steps to reproduce the issue
- Expected vs actual behavior
- Visual Studio version
- Screenshots if applicable

### Suggesting Enhancements

We welcome suggestions for improvements! Known areas that need work:

- Background opacity adjustment for debug menu
- Background opacity adjustment for server control menu
- Additional color variants (light theme, alternate dark themes)
- VS Code port of this theme
- Color accessibility improvements
- Documentation improvements

## Development Process

### Making Changes to the Theme

1. **Fork the repository** and create a new branch from `main`
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - For color adjustments, edit `neotokyo.vstheme`
   - Use a consistent XML formatting style
   - Test your changes in Visual Studio

3. **Test thoroughly**
   - Import your modified theme in Visual Studio
   - Check various UI elements (editor, menus, dialogs, debug windows, etc.)
   - Verify colors are readable and maintain good contrast
   - Test with and without ClaudiaIDE background

4. **Document your changes**
   - Update CHANGELOG.md under the `[Unreleased]` section
   - Add comments in the theme file if adding new categories
   - Update README.md if changing functionality

5. **Submit a pull request**
   - Provide a clear description of your changes
   - Reference any related issues
   - Include before/after screenshots if applicable

### Theme File Structure

The `neotokyo.vstheme` file is XML-based with the following structure:

```xml
<Themes>
  <Theme Name="dark claudia" GUID="{...}">
    <Category Name="CategoryName" GUID="{...}">
      <Color Name="ElementName">
        <Background Type="CT_RAW" Source="AARRGGBB" />
        <Foreground Type="CT_RAW" Source="AARRGGBB" />
      </Color>
    </Category>
  </Theme>
</Themes>
```

**Color Format:**
- `CT_RAW`: Direct color value in ARGB format (AA = alpha, RR = red, GG = green, BB = blue)
- Example: `FF252526` = fully opaque dark gray
- Alpha channel (AA) controls transparency: FF = opaque, 00 = fully transparent

**Finding Elements to Modify:**
- Search for the UI element name (e.g., "Debug", "Editor", "Menu")
- Categories are organized by Visual Studio feature areas
- Some elements may be defined in multiple categories

### Color Guidelines

When modifying colors:

- **Maintain contrast ratios** for accessibility (WCAG AA minimum: 4.5:1 for normal text, 3:1 for large text)
- **Preserve the dark theme aesthetic** - avoid jarring bright colors
- **Test with code syntax highlighting** to ensure readability
- **Consider colorblind users** - don't rely solely on color to convey information
- **Use the existing color palette** where possible for consistency

### Code Style

- Use 2-space indentation in XML files
- Keep line length reasonable (wrap long lines)
- Add blank lines between major sections for readability
- Use descriptive commit messages following [Conventional Commits](https://www.conventionalcommits.org/)

### Commit Message Format

```
type(scope): brief description

Longer explanation if needed

Fixes #issue-number
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Formatting, color adjustments
- `refactor`: Code restructuring
- `test`: Adding tests
- `chore`: Maintenance tasks

**Examples:**
```
feat(theme): add lighter variant for debug menu backgrounds

fix(colors): improve contrast ratio for selected text
Fixes #123

docs(readme): add troubleshooting section for VS 2022
```

## Getting Help

If you need help or have questions:

- Check existing [issues](https://github.com/stfn-c/neotokyo/issues)
- Review the [ClaudiaIDE documentation](https://github.com/buchizo/ClaudiaIDE)
- Open a new issue with the `question` label

## Recognition

All contributors will be recognized in the project. Thank you for helping make NeoTokyo better!

## License

By contributing to this project, you agree that your contributions will be licensed under the MIT License.
