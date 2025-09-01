# Installation Guide

This guide will help you install and set up the Advanced Image Labeling Tool on your system.

## Option 1: Installer (Recommended)

### Download
1. Go to the [[Releases page](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/releases)](https://github.com/hafiz-m-awais/advanced-image-labeling-tool/releases)
2. Download the latest `Image_Labeling_Tool_Setup.exe`

### Installation
1. Run the downloaded installer as Administrator
2. Follow the setup wizard:
   - Accept the license agreement
   - Choose installation directory (default recommended)
   - Select desktop shortcut option
   - Click "Install"
3. Launch from Start Menu or desktop shortcut

### System Integration
The installer automatically:
- Creates Start Menu entries
- Adds desktop shortcut (if selected)
- Sets up file associations
- Configures uninstaller

## Option 2: Run from Source

### Prerequisites
- Python 3.6 or higher
- pip package manager

### Installation Steps
```bash
# Clone the repository
git clone https://github.com/hafiz-m-awais/advanced-image-labeling-tool.git
cd advanced-image-labeling-tool

# Create virtual environment (recommended)
python -m venv venv
venv\Scripts\activate  # Windows
source venv/bin/activate  # Linux/Mac

# Install dependencies
pip install -r requirements.txt

# Run the application
python main.py
```

## Verification

To verify your installation:
1. Launch the application
2. Check the title bar shows "Advanced Image Labeling Tool"
3. Try loading a sample image using File → Load Single Image
4. Confirm all toolbar buttons are visible and responsive

## Troubleshooting

### Common Issues

**Application won't start:**
- Ensure you're running Windows 7 or later
- Try running as Administrator
- Check Windows Defender hasn't blocked the file

**Missing dependencies (source installation):**
```bash
pip install --upgrade pip
pip install -r requirements.txt --force-reinstall
```

**Permission errors:**
- Run installer as Administrator
- Disable antivirus temporarily during installation

## Uninstallation

### Installer version:
- Use Windows "Add or Remove Programs"
- Or run the uninstaller from Start Menu

### Source version:
- Delete the project folder
- Remove virtual environment if created

## Next Steps

Once installed, see the [User Manual](User-Manual) for detailed usage instructions.