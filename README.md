# Akonio Material Theme

Dark, light, grey, glass, and AI color themes for Visual Studio Code, with a matching file icon theme.

**Current release: [v8.1.0](https://github.com/achilleslinux/Akonio-Material-Theme/releases/tag/v8.1.0).** This version adds **Akonio AI**, a warm graphite theme that keeps violet for AI suggestions, and reworks **Akonio Glass** with frosted panes and translucent popups.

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
| **Akonio Glass** | Frosted panes over a clear night editor, with translucent popups and prism syntax colors |
| **Akonio AI** | Warm graphite built for long coding sessions, with violet reserved for AI suggestions |

### Akonio Glass

<p>
  <img src="images/akonio-glass.png" width="96" alt="Akonio Glass icon">
</p>

Akonio Glass treats the editor as clear glass and the surrounding panes as frosted glass, edged with fine borders that catch the light. Hovers, suggestions, menus, Quick Open, notifications, and the find widget are translucent, so your code shows through faintly behind them. Selections, list highlights, inputs, and buttons are tinted light rather than solid blocks.

Syntax colors are spaced evenly around the spectrum at the same brightness, like light split through a prism: lilac keywords, azure functions, aqua operators, mint strings, champagne types, peach numbers, and rose tags. JSON keys step through the same spectrum as they nest deeper.

VS Code cannot make the window itself see-through, so the side bar, panel, and title and status bars are solid colors that look frosted.

### Akonio AI

Akonio AI is designed for long coding sessions where you read and review a lot of AI-written code.

- **Violet always means AI.** Inline suggestions, inline chat, proposed edits, and chat use violet, and no syntax color does. A suggestion can never look like code you wrote. A pending AI insertion is violet until you accept it; normal diffs stay green and red.
- **Hue shows the category, brightness shows the role.** Functions are gold: bright where they are declared, pale where they are called. Types are sky blue, bright where declared. You can find where things are defined by scanning for the brighter shades.
- **Control flow stands out.** `if`, `return`, `throw`, `await`, `&&`, `!`, ternaries, and Rust's `?` and `mut` are coral. Declaration keywords such as `const`, `function`, and `import` are a quieter shade of the same hue.
- **You can see where values change.** When the cursor is on a variable, places that write to it are highlighted in coral and places that read it in steel blue. With semantic highlighting, mutable bindings are underlined, `unsafe` code is red, and deprecated APIs are struck through.
- **Comments are easy to read.** Comments and docstrings use a muted green-grey that stays legible instead of fading out.
- **Review-friendly diffs.** Changed words are marked more strongly than changed lines, so small edits are easy to spot.

The background is a warm graphite instead of black. Select **Akonio AI** from the Color Theme picker.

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

Versioned `.vsix` files are attached to [GitHub Releases](https://github.com/achilleslinux/Akonio-Material-Theme/releases). The current package is [akonio-8.1.0.vsix](https://github.com/achilleslinux/Akonio-Material-Theme/releases/download/v8.1.0/akonio-8.1.0.vsix).

```shell
code --install-extension akonio-8.1.0.vsix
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
