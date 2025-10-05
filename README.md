# Rithmic RTrader Pro on macOS

Native macOS application launcher for Rithmic RTrader Pro running via Wine.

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

## License

This is a launcher wrapper. RTrader Pro is proprietary software owned by Rithmic LLC.
