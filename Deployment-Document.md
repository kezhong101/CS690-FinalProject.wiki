# FitnessApp Deployment Guide

## Overview

This guide explains how to download, install, and run the FitnessApp application on your computer. The application is a console-based fitness activity tracker that runs on Windows, macOS, and Linux.

## System Requirements

- **.NET Runtime 10.0** or later

## Installation Steps

### Step 1: Install .NET Runtime

The FitnessApp requires the .NET 10.0 runtime to run. If you don't have it installed, follow these steps:

#### On Windows
1. Visit https://dotnet.microsoft.com/download/dotnet/10.0
2. Click "Download .NET Runtime" (not SDK)
3. Run the installer
4. Follow the installation wizard
5. Restart your computer

#### On macOS
1. Visit https://dotnet.microsoft.com/download/dotnet/10.0
2. Click "Download .NET Runtime" for macOS
3. Open the `.pkg` installer
4. Follow the installation wizard

#### On Linux (Ubuntu/Debian)
```bash
wget https://dot.net/v1/dotnet-install.sh -O dotnet-install.sh
chmod +x dotnet-install.sh
./dotnet-install.sh --runtime dotnet --version 10.0
```

### Step 2: Download the Application

#### Option A: Download Pre-built Release (Recommended)
1. Visit the [GitHub Releases page](https://github.com/kezhong101/CS690-FinalProject/releases)
2. Download the latest release for your platform:
   - Windows: `FitnessApp-win-x64.zip`
   - macOS: `FitnessApp-osx-x64.zip`
   - Linux: `FitnessApp-linux-x64.zip`
3. Extract the ZIP file to your desired location

#### Option B: Clone from GitHub and Build
```bash
# Clone the repository
git clone https://github.com/kezhong101/CS690-FinalProject.git

# Navigate to the project
cd CS690-FinalProject/FinalProject/FitnessApp

# Publish the application
dotnet publish -c Release -o ../../FitnessApp-Release
```

### Step 3: Verify Installation

To verify that .NET is installed correctly, open a terminal/command prompt and run:
```bash
dotnet --version
```

You should see version 10.0.0 or later.

## Running the Application

### On Windows

#### Option 1: Double-click the Executable
1. Navigate to the FitnessApp directory
2. Double-click `FitnessApp.exe`
3. The console window will open

#### Option 2: Command Prompt
1. Open Command Prompt (cmd.exe)
2. Navigate to the FitnessApp directory:
   ```
   cd path\to\FitnessApp
   ```
3. Run:
   ```
   FitnessApp.exe
   ```

### On macOS / Linux

1. Open Terminal
2. Navigate to the FitnessApp directory:
   ```bash
   cd path/to/FitnessApp
   ```
3. Run:
   ```bash
   ./FitnessApp
   ```

If you get a permission error, make the file executable first:
```bash
chmod +x FitnessApp
./FitnessApp
```

## Using the Application

Once FitnessApp starts, you'll see an interactive menu:

1. **Select User** - Choose which user you want to log activities for
2. **Log Activity** - Record a new activity (currently supports Jogging)
3. **View History & Compare** - Review past activities (under development)
4. **Goals** - Set fitness goals (under development)
5. **Shared Goals** - Share goals with other users (under development)
6. **End** - Exit the application

### Quick Start: Logging a Jog

1. Select "Select User" and choose a user
2. Select "Log Activity"
3. Choose "Jogging"
4. Enter start time in HHMM format (e.g., `0600` for 6:00 AM)
5. Enter end time in HHMM format (e.g., `0630` for 6:30 AM)
6. Your jog is logged! View the summary table on screen

## Data Storage

- Your activity data is stored in a file called `jog-data.txt` in the same directory as the application
- The data file is automatically created when you first log an activity
- You can back up your data by copying this file
- The data persists between sessions

## Uninstalling

### On Windows
1. Navigate to Settings → Apps & Features
2. Find "FitnessApp"
3. Click Uninstall (if formally installed via installer)
4. Or simply delete the folder where FitnessApp is located

**Note**: If you installed the .NET Runtime separately, you may want to keep it for other applications.

### On macOS / Linux
Simply delete the FitnessApp folder:
```bash
rm -rf /path/to/FitnessApp
```

## Troubleshooting

### ".NET Runtime not found"
- Ensure you've installed .NET 10.0 runtime (not just the SDK)
- Verify installation: `dotnet --version` should return 10.0.0 or later
- Restart your computer after installing .NET

### "FitnessApp.exe is not recognized"
- Ensure you're in the correct directory where FitnessApp is located
- Use full path: `C:\Users\YourName\Downloads\FitnessApp\FitnessApp.exe`

### Application crashes immediately
- Check that you're using .NET 10.0 or later
- Try running from a terminal to see error messages
- Ensure file permissions allow reading/writing to the application directory

### Can't run on macOS
- You may need to allow the app in Security settings:
  1. Go to System Preferences → Security & Privacy
  2. Click "Open Anyway" when prompted

### Time input format errors
- Ensure you enter time in 24-hour **HHMM** format
- Examples: `0600`, `1430`, `2300`
- Do not use colons (`:`) or other separators

## Updating the Application

To get the latest version:

1. Visit the GitHub Releases page
2. Download the latest release
3. Extract it to a new folder
4. Your existing `jog-data.txt` will remain in the old folder - copy it to the new folder if needed