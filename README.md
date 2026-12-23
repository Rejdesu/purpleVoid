# Purple Void for Visual Studio Code

A dark Visual Studio Code theme featuring deep black backgrounds and carefully balanced purple accents. Designed for a clean, consistent appearance across the editor and workbench.

## Installation

Install Purple Void through either of these extension registries:

[![Visual Studio Marketplace](https://img.shields.io/badge/Visual%20Studio%20Marketplace-Install-%23b190fc?logo=visualstudio)](https://marketplace.visualstudio.com/items?itemName=Rej.purpleVoid)

[![Open VSX Registry](https://img.shields.io/badge/Open%20VSX-Install-%23b190fc?logo=visualstudio)](https://open-vsx.org/extension/Rej/purpleVoid)

After installation:

1. Open the Command Palette (`Ctrl+Shift+P` on Windows/Linux or `Cmd+Shift+P` on macOS).
2. Search for **Preferences: Color Theme**.
3. Select **Void**.

## Manual Installation

You can also package and install the theme manually.

### Step 1. Clone or download the repository

Clone the repository:

```bash
git clone https://github.com/Rejdesu/purpleVoid.git
cd purpleVoid
```

Alternatively, download the repository as a ZIP file and extract it.

### Step 2. Package the extension

Make sure [Node.js and npm](https://nodejs.org/) are installed.

Install the Visual Studio Code Extension Manager (`vsce`):

```bash
npm install -g @vscode/vsce
```

From the repository's root directory, run:

```bash
vsce package
```

This creates a `.vsix` package that can be installed in Visual Studio Code or VSCodium.

### Step 3. Install the VSIX

In Visual Studio Code or VSCodium:

1. Open the Extensions view.
2. Open the **More Actions** menu (`...`).
3. Select **Install from VSIX...**.
4. Choose the generated `.vsix` file.

Alternatively, install it through your terminal.

**Visual Studio Code:**

```bash
code --install-extension purpleVoid-1.0.4.vsix
```

**VSCodium:**

```bash
codium --install-extension purpleVoid-1.0.4.vsix
```

These commands work on Windows, Linux, and macOS, provided the corresponding command-line executable is available in your system's PATH.

## Preview

![Purple Void - Default](img/default.png)

![Purple Void - Command Palette](img/commandPalette.png)

![Purple Void - Terminal](img/panelTerminal.png)

## License

Purple Void is released under the [MIT License](LICENSE).

[![License: MIT](https://img.shields.io/github/license/Rejdesu/purpleVoid?logo=github)](LICENSE)