# FitnessApp User Guide

## Overview

FitnessApp is a console-based daily activity tracker designed to help you log and monitor your fitness activities. The application allows you to track jogging and push-up sessions, and view your activity history.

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
  - **Push-ups**: Log push-up sessions by entering the number of push-ups completed. The app will show a table of your entries and your daily total.
  - **Strength Training**: Placeholder for future strength training tracking

#### Logging a Jogging Session
1. Select "Log Activity" from the main menu
2. Choose "Jogging" as your activity
3. Enter your start time in **HHMM** (e.g., 0600) or **HH:mm** (e.g., 06:00) 24-hour format
4. Enter your end time in **HHMM** or **HH:mm** format
5. The app will automatically record the timestamp when the entry was created
6. A table will display all jogging entries, including the calculated duration for each session

#### Logging a Push-up Session
1. Select "Log Activity" from the main menu
2. Choose "Push-ups" as your activity
3. Enter the number of push-ups (must be a positive whole number)
4. The app will display a table of all your push-up entries and your total for today

### 3. View History & Compare
- Browse your recorded jogging and push-up sessions (under development)
- Compare activities between users (under development)

### 4. Goals
- Set and track your fitness goals (under development)

### 5. Shared Goals
- Share and collaborate on goals with other users (under development)

### 6. End
- Exit the application

## Data Storage

All activity data is automatically saved in the application directory:
- Jogging data: `jog-data.txt` (pipe-delimited)
- Push-up data: `pushup-data.txt` (pipe-delimited)

**Jogging data format:**
```
UserName|StartTime|EndTime|RecordedDateTime
```
Example:
```
Ethan Smith|06:00|18:00|2026-03-02T14:30:45.1234567
Jane Doe|07:30|08:30|2026-03-02T15:45:20.9876543
```

**Push-up data format:**
```
UserName|Count|RecordedDateTime
```
Example:
```
Ethan Smith|20|2026-03-19T15:26:02.8969227+00:00
```

The application automatically creates the data files if they don't exist.

## Tips

- Time entries can be in **HHMM** or **HH:mm** format (24-hour format)
- Push-up count must be a positive whole number
- Always select a user before attempting to log activities
- Your data persists between sessions and is stored locally
- The recorded timestamp is automatically set to the current time when you log an entry

## Troubleshooting

**"Please select a user first!"**
- Make sure you've selected a user from "Select User" before accessing other features

**"Please enter time in HHmm or HH:mm format"**
- Check that your time entries are in either 4-digit (e.g., 0615) or colon-separated (e.g., 06:15) 24-hour format
- Use 24-hour format (0-23 for hours, 0-59 for minutes)

**"Please enter a positive whole number for push-up count."**
- Enter a number greater than zero for push-ups

## Future Enhancements

The following features are planned for future releases:
- Complete implementation of strength training tracking
- Activity history viewing and comparison
- Goal setting and management
- Multi-user goal sharing functionality
- Advanced reporting and statistics
