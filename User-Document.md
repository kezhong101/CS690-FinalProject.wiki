# FitnessApp User Guide

## Overview

FitnessApp is a console-based daily activity tracker designed to help you log and monitor your fitness activities. The application allows you to track jogging sessions and view your activity history.

## Getting Started

When you launch FitnessApp, you'll be presented with a main menu using an interactive selection prompt. Navigate through the menu using your arrow keys and press Enter to select an option.

## Features

### 1. Select User
- Choose from the available users in the system
- Currently available users:
  - Ethan Smith
  - Jane Doe
- You must select a user before logging activities
- The current selected user is displayed on screen

### 2. Log Activity
- Add new activity entries for the selected user
- Available activities:
  - **Jogging**: Log jogging sessions with start and end times
  - **Push-ups**: Placeholder for future push-up tracking
  - **Strength Training**: Placeholder for future strength training tracking

#### Logging a Jogging Session
1. Select "Log Activity" from the main menu
2. Choose "Jogging" as your activity
3. Enter your start time in **HHMM** format (e.g., 0600 for 6:00 AM, 1430 for 2:30 PM)
4. Enter your end time in **HHMM** format
5. The app will automatically record the timestamp when the entry was created
6. A table will display all jogging entries for easy review

### 3. View History & Compare
- Browse your recorded jogging sessions (under development)
- Compare activities between users (under development)

### 4. Goals
- Set and track your fitness goals (under development)

### 5. Shared Goals
- Share and collaborate on goals with other users (under development)

### 6. End
- Exit the application

## Data Storage

All activity data is automatically saved to `jog-data.txt` in the application directory. The data is stored in a pipe-delimited format:

```
UserName:StartTime:EndTime:RecordedDateTime
```

Example:
```
Ethan Smith:06:00:18:00:2026-03-02T14:30:45.1234567
Jane Doe:07:30:08:30:2026-03-02T15:45:20.9876543
```

The application automatically creates the data file if it doesn't exist.

## Tips

- Time entries must be in **HHMM** format (24-hour format)
- Always select a user before attempting to log activities
- Your data persists between sessions and is stored locally
- The recorded timestamp is automatically set to the current time when you log an entry

## Troubleshooting

**"Please select a user first!"**
- Make sure you've selected a user from "Select User" before accessing other features

**"Please enter time in HHmm format"**
- Check that your time entries are exactly 4 digits (e.g., 0615 not 615)
- Use 24-hour format (0-23 for hours, 0-59 for minutes)

## Future Enhancements

The following features are planned for future releases:
- Complete implementation of push-up tracking
- Complete implementation of strength training tracking
- Activity history viewing and comparison
- Goal setting and management
- Multi-user goal sharing functionality
- Advanced reporting and statistics
