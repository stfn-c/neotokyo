# NeoTokyo Theme

A modern, dark color theme for Visual Studio 2019/2022 with custom background image support.

## Features

- Dark, minimalist color scheme optimized for extended coding sessions
- Custom background image integration via ClaudiaIDE extension
- Comprehensive UI element customization
- Carefully crafted color palette for optimal readability and reduced eye strain

## Preview

![preview 1](https://i.imgur.com/Ex8E36g.png)
![preview 2](https://i.imgur.com/o1hpbA8.png)

## Requirements

- Visual Studio 2019 or Visual Studio 2022
- [ClaudiaIDE](https://github.com/buchizo/ClaudiaIDE) extension
- Color Theme Editor for Visual Studio 2019/2022

## Installation

### Step 1: Install Extensions

Install the required extensions through Visual Studio:

1. Navigate to **Extensions > Manage Extensions > Online**
2. Search for and install **ClaudiaIDE**
3. Search for and install **Color Theme Editor for Visual Studio 2019** (or 2022)
4. **Important**: Close Visual Studio completely to finalize the installation

### Step 2: Configure Background Image (Optional)

1. Download this repository
2. In Visual Studio, configure ClaudiaIDE settings:
   - Go to **Tools > Options > ClaudiaIDE**
   - Set the background image path to `claudia-background.jpg` from this repository
   - Adjust opacity and positioning to your preference

![claudia settings](https://i.imgur.com/r38xsDU.png)

### Step 3: Import Theme

1. Download `neotokyo.vstheme` from this repository
2. In Visual Studio, go to **Tools > Customize Colors > Import Theme**
3. Select the downloaded `neotokyo.vstheme` file
4. Restart Visual Studio to apply the theme

## Customization

You can use any background image of your choice by pointing ClaudiaIDE to your preferred image file. The included `claudia-background.jpg` is provided as a default option.

## Troubleshooting

**Extensions not installing?**
- Ensure you completely close Visual Studio after clicking install
- Check that you're not running Visual Studio as administrator (can cause extension installation issues)

**Background image not showing?**
- Verify the image path in ClaudiaIDE settings is correct
- Ensure the image file exists and is accessible
- Try adjusting the opacity settings

**Theme colors not applying?**
- Restart Visual Studio after importing the theme
- Check that the theme is selected in **Tools > Theme**

For issues related to the background image extension, consult the [ClaudiaIDE documentation](https://github.com/buchizo/ClaudiaIDE).

For issues with this theme, please [open an issue](https://github.com/stfn-c/neotokyo/issues).

## Contributing

Contributions are welcome! Some areas that could use improvement:

- Background opacity adjustment for debug menu
- Background opacity adjustment for server control menu
- Additional color variants
- VS Code port of this theme

Please feel free to submit a pull request or open an issue to discuss proposed changes.

## Compatibility

- **Tested on**: Visual Studio 2019
- **Should work on**: Visual Studio 2022 (color theme format is compatible)

## License

MIT License - see [LICENSE](LICENSE) file for details.

## Acknowledgments

- Background image integration powered by [ClaudiaIDE](https://github.com/buchizo/ClaudiaIDE)
