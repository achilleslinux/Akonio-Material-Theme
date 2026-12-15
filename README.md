# Akonio Material Theme

Dark, light, grey, and glass color themes for Visual Studio Code, with a matching file icon theme.

**Current release: [v8.0.2](https://github.com/achilleslinux/Akonio-Material-Theme/releases/tag/v8.0.2).** This version adds **Akonio Glass**, a frosted dark theme with ice-cyan focus, hairline borders, and a cooler syntax palette.

[![Version](https://img.shields.io/visual-studio-marketplace/v/AvinashKumar.akonio)](https://marketplace.visualstudio.com/items?itemName=AvinashKumar.akonio)
[![Installs](https://img.shields.io/visual-studio-marketplace/i/AvinashKumar.akonio)](https://marketplace.visualstudio.com/items?itemName=AvinashKumar.akonio)
[![Downloads](https://img.shields.io/visual-studio-marketplace/d/AvinashKumar.akonio)](https://marketplace.visualstudio.com/items?itemName=AvinashKumar.akonio)
[![License](https://img.shields.io/badge/license-MIT-blue)](LICENSE.txt)

![Akonio preview](images/preview.png)

## Themes

| Theme | Look |
| --- | --- |
| **Akonio Dark** | Near-black editor with gold highlights |
| **Akonio Light** | Light workbench for daytime reading |
| **Akonio Grey** | Soft grey surfaces with the same syntax colors |
| **Akonio Glass** | Frosted midnight panes, ice-cyan focus, and cool syntax colors |

<p>
  <img src="images/akonio-glass.png" width="96" alt="Akonio Glass icon">
</p>

Akonio Glass uses layered slate surfaces, hairline cyan borders, and a cool syntax palette: violet keywords, aqua operators, mint strings, and warm constants. Select **Akonio Glass** from the Color Theme picker.

## Install

From VS Code, open Quick Open (`Ctrl+P` on Linux and Windows, `Cmd+P` on macOS) and run:

```text
ext install AvinashKumar.akonio
```

Or install from a terminal:

```shell
code --install-extension AvinashKumar.akonio
```

The extension is also on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=AvinashKumar.akonio).

### Install a release package

Versioned `.vsix` files are attached to [GitHub Releases](https://github.com/achilleslinux/Akonio-Material-Theme/releases). The current package is [akonio-8.0.2.vsix](https://github.com/achilleslinux/Akonio-Material-Theme/releases/download/v8.0.2/akonio-8.0.2.vsix).

```shell
code --install-extension akonio-8.0.2.vsix
```

You can also use **Extensions: Install from VSIX...** from the Command Palette.

## Use it

1. Open the Command Palette (`Ctrl+Shift+P` or `Cmd+Shift+P`).
2. Run **Preferences: Color Theme** and choose an Akonio variant.
3. Run **Preferences: File Icon Theme** and choose **Akonio**.

## Development

Package a local build:

```shell
npm install
npm run package
```

Report bugs and ideas in [GitHub Issues](https://github.com/achilleslinux/Akonio-Material-Theme/issues).

## License

[MIT](LICENSE.txt)
