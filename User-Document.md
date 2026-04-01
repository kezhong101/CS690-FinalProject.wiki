# FitnessApp User Guide

## Overview

FitnessApp is a console-based fitness activity tracker designed to help you log, monitor, and collaborate on your fitness activities. The application allows you to track jogging, push-up, and strength training sessions, set personal and shared goals, view your activity history, and compare progress with others.

## Getting Started

When you launch FitnessApp, you'll be presented with a main menu using an interactive selection prompt. Navigate through the menu using your arrow keys and press Enter to select an option.

## Features

### 1. Select User
- Choose from the available users in the system
- Currently available users:
  - Ethan Smith
  - Jane Doe
- You must select a user before logging activities or managing goals
- The current selected user is displayed on screen

### 2. Log Activity
- Add new activity entries for the selected user
- Available activities:
  - **Jogging**: Log jogging sessions with start and end times
  - **Push-ups**: Log push-up sessions by entering the number of push-ups completed
  - **Strength Training**: Log strength training sessions with start and end times

#### Logging a Jogging Session
1. Select "Log Activity" from the main menu
2. Choose "Jogging" as your activity
3. Enter your start time in **HHMM** (e.g., 0600) or **HH:mm** (e.g., 06:00) 24-hour format
4. Enter your end time in **HHMM** or **HH:mm** format
5. The app will automatically record the timestamp when the entry was created
6. A table will display all your jogging entries, including the calculated duration for each session

#### Logging a Push-up Session
1. Select "Log Activity" from the main menu
2. Choose "Push-ups" as your activity
3. Enter the number of push-ups (must be a positive whole number)
4. The app will display a table of all your push-up entries and your total for today

#### Logging a Strength Training Session
1. Select "Log Activity" from the main menu
2. Choose "Strength Training" as your activity
3. Enter your start time in **HHMM** (e.g., 0600) or **HH:mm** (e.g., 06:00) 24-hour format
4. Enter your end time in **HHMM** or **HH:mm** format
5. The app will automatically record the timestamp when the entry was created
6. A table will display all your strength training entries, including the calculated duration for each session

### 3. View History & Compare
- View your workout summaries showing total durations for jogging, push-ups (daily count), and strength training
- Compare your activities between two specific dates
- See detailed breakdowns of individual sessions for each activity type

### 4. Goals
- Create personal fitness goals for different activities and time periods
- View your goals and track progress
- View detailed goal information including individual progress for shared goals

#### Creating a Goal
1. Select "Goals" → "Create Goal" from the main menu
2. Choose the activity (Jogging, Push-ups, or Strength Training)
3. Select the goal period (Daily, Weekly, or Monthly)
4. The target type is automatically set based on activity:
   - Push-ups: Count (number of push-ups)
   - Jogging/Strength Training: Duration (minutes)
5. Enter the target value
6. Optionally mark the goal as shared
7. Add a description for your goal

#### Viewing Goals
- Select "Goals" → "View Goals" to see all your goals in a table format
- Shows goal type, activity, period, target, current progress, and participants

#### Viewing Goal Details
- Select "Goals" → "View Goal Details" to examine a specific goal in depth
- For shared goals, displays individual progress for each participant plus combined progress

### 5. Shared Goals
- Discover and join shared fitness goals created by other users
- Collaborate on group fitness objectives
- View individual contributions to shared goals

#### Joining a Shared Goal
1. Select "Shared Goals" from the main menu
2. Browse available shared goals (shows creator, activity, target, participants)
3. Choose a goal to join (only goals you haven't joined yet are shown)
4. Confirm joining to become a participant

### 6. End
- Exit the application

## Data Storage

All activity data and goals are automatically saved in the application directory:
- Jogging data: `jog-data.txt` (pipe-delimited)
- Push-up data: `pushup-data.txt` (pipe-delimited)
- Strength training data: `strength-data.txt` (pipe-delimited)
- Goals data: `goals-data.txt` (pipe-delimited)

**Jogging data format:**
```
UserName|StartTime|EndTime|RecordedDateTime
```
Example:
```
Ethan Smith|06:00|18:00|2026-03-02T14:30:45.1234567
```

**Push-up data format:**
```
UserName|Count|RecordedDateTime
```
Example:
```
Ethan Smith|20|2026-03-19T15:26:02.8969227+00:00
```

**Strength training data format:**
```
UserName|StartTime|EndTime|RecordedDateTime
```
Example:
```
Jane Doe|07:00|08:30|2026-04-01T09:15:30.4567890
```

**Goals data format:**
```
CreatorName|ActivityName|Period|TargetType|TargetCount|TargetDurationMinutes|CreatedDateTime|Description|IsShared|Participants
```
Example:
```
Ethan Smith|Jogging|Weekly|Duration|0|180|2026-04-01T10:00:00.0000000|Run 3 hours per week|True|Ethan Smith,Jane Doe
```

The application automatically creates the data files if they don't exist.

## Tips

- Time entries can be in **HHMM** or **HH:mm** format (24-hour format)
- Push-up count must be a positive whole number
- Always select a user before attempting to log activities or manage goals
- Your data persists between sessions and is stored locally
- The recorded timestamp is automatically set to the current time when you log an entry
- Shared goals allow multiple users to contribute toward a common objective
- Progress tracking shows all-time contributions for better visibility

## Troubleshooting

**"Please select a user first!"**
- Make sure you've selected a user from "Select User" before accessing other features

**"Please enter time in HHmm or HH:mm format"**
- Check that your time entries are in either 4-digit (e.g., 0615) or colon-separated (e.g., 06:15) 24-hour format
- Use 24-hour format (0-23 for hours, 0-59 for minutes)

**"Please enter a positive whole number for push-up count."**
- Enter a number greater than zero for push-ups

**No progress showing in goals**
- Ensure you have logged activities that match the goal's activity type
- Progress shows all-time data for better tracking