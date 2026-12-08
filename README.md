# MHXX/MHGU Save Manager

A web-based save file manager for Monster Hunter games (MHXX 3DS, MHXX Switch, MHGU Switch) with Neobrutalism themed UI.

## Features

### Save File Management
- **Load saves**: Import `.saveslot` files from MHXX 3DS, MHXX Switch, or MHGU Switch
- **Save slots**: View and manage 3 save slots per game
- **New game**: Create fresh save slots from MHXX 3DS template
- **Delete slots**: Remove existing save data

### Export & Import
- **Export saves**: Export save data with or without DLC palicoes
- **Import saves**: Import from existing save slot files
- **Cross-game support**: MHXX 3DS (0x481D88), MHXX Switch (0x481DAC), MHGU Switch (0x4EB8BC)

### DLC Palico Management
- **Manage 60+ palicoes**: Enable/disable DLC cats for MH4U, MHGen, MHX, MHXX, MHX Collab, MHGU
- **Toggle language**: Switch between EN and JP palico names
- **Set defaults**: Restore default palico selection
- **Uncheck all**: Deselect all palicoes

### Character Skills
- **Export charms**: Export charm data in CSV/Text format
- **Import format**: `#Format: Slots,Skill1,Points1,Skill2,Points2`
- Support for Athena and mhxx.wiki-db charm databases

### DUMMY Data Handling
- **Detect DUMMY instances**: Find and report DUMMY data in equipment
- **Remove DUMMY**: Clean DUMMY flags from save data (weapons/armor preserved)
- **Safety check**: Warns before removing equipped/fused items

### Game Information Display
- **Slot details**: Name, gender (♂/♀), HR level, funds, play time
- **Game type selector**: MHXX 3DS, MHXX Switch, MHGU Switch
- **DUMMY removal toggles**: Per-slot visibility

## Controls & Interface

### Keyboard
- **New save**: Triggered from main menu
- **Load save**: Opens file picker
- **DLC Palicoes**: Opens palico management popup

### Mouse
- **Drag & drop**: Drop save files onto slots
- **Hover effects**: Red overlay on save items
- **Button interactions**: All buttons have Neobrutalism styling

### Theme Colors
- **Primary accent**: `#ff6b6b` (Monster Hunter red)
- **Dark background**: `#0d0d0d` to `#1a1a1a` gradient
- **Text**: `#e0e0e0` light on dark
- **Rodin font**: Custom PS3 font

## File Structure

```
MHXX-MHGU Save Manager/
├── index.html          # Main HTML structure
├── assets/
│   ├── style.css       # Neobrutalism CSS theme
│   └── drag.css       # Drag item styling
├── scripts/
│   └── main.js        # Core save management logic
├── .gitignore         # Git ignore rules
└── README.md          # This file
```

## Supported Games

| Game | Code | Size |
|------|------|------|
| MHXX 3DS (JP) | 0x481D88 | 3,014,664 bytes |
| MHXX Switch (JP) | 0x481DAC | 3,014,664 bytes |
| MHGU Switch (EN) | 0x4EB8BC | 5,037,180 bytes |

## Technical Notes

- Built with vanilla JavaScript (no frameworks)
- Uses FileReader for save file parsing
- Uint8Array for binary save data manipulation
- Blob + ObjectURL for file downloads
- Compatible with Godot 4.7.2 RPG projects using similar save formats

## Credits

- **Font**: SCE-PS3 Rodin LATIN Regular (embedded OTF)
- **Design**: Neobrutalism theme with Monster Hunter red accent
- **Format**: MHXX/MHGU binary save file structure