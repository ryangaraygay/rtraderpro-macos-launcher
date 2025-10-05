# Rithmic RTrader Pro on macOS

Native macOS application launcher for Rithmic RTrader Pro running via Wine.

⚠️ **IMPORTANT**: Please read [DISCLAIMER.md](DISCLAIMER.md) before using this launcher.

## Tested Versions

- **Wine**: 10.0
- **RTrader Pro**: 17.79.0.0 (latest tested, may work with other versions)

## What's Included

- **RTrader Pro.app** - macOS application bundle with icon
- Launches the Windows version of RTrader Pro using Wine
- Proper macOS integration (appears in Applications, Dock, Spotlight)

## Prerequisites

1. **Wine** - Install Wine Stable for macOS
   ```bash
   brew install --cask wine-stable
   ```

2. **RTrader Pro** - Windows application must be installed in Wine prefix at:
   ```
   ~/.wine/drive_c/Program Files (x86)/Rithmic/Rithmic Trader Pro/
   ```

## Installation

1. Copy `RTrader Pro.app` to your Applications folder:
   ```bash
   cp -R "RTrader Pro.app" /Applications/
   ```

2. Launch from Applications folder or add to Dock

## Usage

- Double-click the app like any native macOS application
- The app will launch RTrader Pro via Wine
- Quit RTrader Pro to close the launcher

## How It Works

The app bundle contains:
- **Launcher script** - Bash script that starts Wine with RTrader Pro
- **Icon** - Extracted from the Windows .exe file
- **Info.plist** - macOS application metadata

## Backing Up

To back up the complete installation:
```bash
# Back up the launcher
cp -R "/Applications/RTrader Pro.app" ~/backup/

# Back up Wine prefix and RTrader installation
cp -R ~/.wine ~/backup/wine-prefix
```

## Troubleshooting

**App doesn't launch:**
- Verify Wine is installed: `which wine`
- Check RTrader Pro installation path exists
- Run from Terminal to see errors: `/Applications/RTrader\ Pro.app/Contents/MacOS/RTrader\ Pro`

**Icon doesn't appear:**
- Refresh icon cache: `killall Finder`
- Or log out and back in

**Process check:**
```bash
# Check if RTrader is running
ps aux | grep -i "rithmic\|wine" | grep -v grep
```

In Activity Monitor, search for: `Rithmic` or `wine`

## Technical Details

- **Wine path**: `/usr/local/bin/wine`
- **RTrader path**: `~/.wine/drive_c/Program Files (x86)/Rithmic/Rithmic Trader Pro/`
- **Icon format**: `.icns` (extracted from Windows executable)
- **Bundle identifier**: `com.rithmic.rtrader`

## Disclaimer & Legal

**THIS LAUNCHER IS PROVIDED "AS IS" WITHOUT WARRANTY OF ANY KIND.**

- This repository contains ONLY a launcher wrapper - no proprietary software
- Not affiliated with, endorsed by, or associated with Rithmic LLC or Omnesys Technologies, Inc.
- Users must obtain their own valid RTrader Pro license from Rithmic
- No liability for trading losses, damages, or any consequences of use
- See [DISCLAIMER.md](DISCLAIMER.md) for complete legal notices

## License

This launcher wrapper is licensed under the MIT License - see [LICENSE](LICENSE) for details.

**Note**: RTrader Pro is proprietary software owned by Rithmic LLC and Omnesys Technologies, Inc. This launcher does not include or distribute any proprietary software.
