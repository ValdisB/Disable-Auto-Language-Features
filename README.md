# Disable Auto Language Features
Version: 1.0.0  
Author: Valdis B. 
License: Freeware / Portable  
Platform: Windows 10 / Windows 11 (PowerShell 5+ / PowerShell 7+)

## Overview
Disable Auto Language Features is a minimal, safe PowerShell utility that disables Windows automatic language feature installation.  
It applies three essential policy settings that prevent Windows from downloading language components or showing MUI installation prompts.

This tool is intended for clean, controlled Windows setups where automatic language changes are not desired.
It also helps keep Windows clean and predictable after major Windows Updates, which often attempt to reinstall language components automatically.

## Features
- Disables automatic installation of language features  
- Blocks Windows from downloading language packs in the background  
- Disables MUI installation prompts  
- Uses official policy registry keys  
- Requires administrator rights  
- No files created, no telemetry, no internet access required  
- Fully portable and transparent

## Requirements
- Windows 10 or Windows 11  
- PowerShell 5.0 or newer (including PowerShell 7)  
- Administrator privileges

## How to Use
1. Save the script as `Disable-Auto-Language-Features.ps1`  
2. Run it with PowerShell **as Administrator**  
3. The tool will:
   - Create missing policy paths
   - Apply three registry-based language restrictions
   - Confirm completion
4. Press ENTER to exit

## Notes
- This script modifies only documented Windows policy keys  
- No system files are changed  
- No reboot is required, but some apps may apply changes after restart  
- Safe to run multiple times

## Changelog
### 1.0.0
- Initial release

## Support
If you find this project useful, support it here:
https://paypal.me/ValdisBerzinsh
