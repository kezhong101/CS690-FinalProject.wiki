# FitnessApp Development Guide

## Project Overview

FitnessApp is a console-based .NET 10.0 application for tracking fitness activities. The project is structured as a solution with a main application and unit tests.

## Prerequisites

- .NET 10.0 SDK or later
- Git
- A code editor (VS Code recommended)
- A terminal/command line interface

## Project Structure

```
FinalProject/
├── FinalProject.slnx                 # Solution file
├── FitnessApp/                       # Main application
│   ├── Program.cs                    # Entry point
│   ├── ConsoleUI.cs                  # UI and user interaction
│   ├── DataManager.cs                # Data management and loading
│   ├── Domain.cs                     # Data models (User, Activity, JogData)
│   ├── FileSaver.cs                  # File I/O operations
│   ├── Reports.cs                    # Reporting functionality
│   ├── FitnessApp.csproj             # Project file
│   └── jog-data.txt                  # Data file (created at runtime)
└── FitnessApp.Tests/                 # Unit tests
    ├── FileSaverTests.cs
    └── FitnessApp.Tests.csproj
```

## Setting Up Development Environment

### 1. Clone the Repository
```bash
git clone https://github.com/kezhong101/CS690-FinalProject.git
cd CS690-FinalProject
```

### 2. Navigate to Project Directory
```bash
cd FinalProject/FitnessApp
```

### 3. Restore Dependencies
```bash
dotnet restore
```

### 4. Build the Project
```bash
dotnet build
```

## Running the Application

### From the Command Line
```bash
dotnet run
```

### From Within the IDE
- Press `F5` in Visual Studio or VS Code with the C# extension

## Running Tests

### Run All Tests
```bash
cd ../FitnessApp.Tests
dotnet test
```

### Run Specific Test Class
```bash
dotnet test --filter "FileSaverTests"
```

### Run with Verbose Output
```bash
dotnet test --verbosity detailed
```

## Code Architecture

### Main Components

#### Program.cs
- Entry point for the application
- Initializes ConsoleUI and starts the application

#### ConsoleUI.cs
- Handles all user interface and interactions
- Uses Spectre.Console for formatted console output
- Manages the main menu loop and user selections
- Validates user input for time entries

#### DataManager.cs
- Manages application data (Users, Activities, JogData)
- Implements lazy loading of data from file
- Handles adding new activity records
- Uses FileSaver to persist data

#### Domain.cs
- Contains data models:
  - `User`: Represents a user with a name
  - `Activity`: Represents an activity type
  - `MainNavItem`: Represents a menu item
  - `JogData`: Represents a jogging record with user, start time, end time, and timestamp

#### FileSaver.cs
- Handles reading from and writing to the data file
- Manages file I/O operations
- Persists JogData records in a pipe-delimited format

#### Reports.cs
- Contains reporting logic (under development)
- Placeholder for future analytics and statistics

## Key Design Patterns

### Lazy Loading
- JogData is loaded from file only when needed via `GetAllJogData()` method
- Improves performance for applications with large datasets

### Separation of Concerns
- UI logic is isolated in ConsoleUI
- Data management is handled by DataManager
- File I/O is abstracted in FileSaver
- Domain models are in Domain.cs

## Dependencies

- **Spectre.Console**: Enhanced console output with interactive prompts and tables
- **MS Test Framework**: Built-in test framework for unit tests

Add dependencies in `FitnessApp.csproj` as needed.

## Data File Format

The `jog-data.txt` file stores activity records in pipe-delimited format:
```
UserName:StartTime:EndTime:RecordedDateTime
```

Each field is separated by a colon (`:`). The RecordedDateTime uses ISO 8601 format.

## Common Development Tasks

### Adding a New Activity
1. Update the Activities list in `DataManager` constructor
2. Add corresponding UI handling in `ConsoleUI.Show()` method
3. Implement data collection and storage logic

### Adding a New User
1. Update the Users list in `DataManager` constructor

### Modifying Data Persistence
1. Edit `FileSaver.cs` for file format changes
2. Update parsing logic in `DataManager.EnsureJogDataLoaded()` if format changes

### Adding New Features
1. Add data models to `Domain.cs`
2. Extend `DataManager` for business logic
3. Update `ConsoleUI` for user interaction
4. Add unit tests in `FitnessApp.Tests`

## Building for Release

```bash
dotnet publish -c Release -o ./bin/Release/publish
```

The executable and all dependencies will be in the `publish` directory.

## Debugging

### Using VS Code
1. Install the C# extension
2. Set breakpoints by clicking in the left margin
3. Press `F5` to start debugging
4. Use the Debug toolbar to step through code

### Console Output
Use `Console.WriteLine()` or `AnsiConsole.MarkupLine()` (from Spectre.Console) for debugging output.

## Testing Standards

- Place all test files in the `FitnessApp.Tests` directory
- Follow naming convention: `[Feature]Tests.cs`
- Use MS Test attributes: `[TestClass]`, `[TestMethod]`
- Aim for good code coverage of business logic

## Git Workflow

```bash
# Create a feature branch
git checkout -b feature/feature-name

# Make changes and commit
git add .
git commit -m "Descriptive commit message"

# Push to remote
git push origin feature/feature-name

# Create a pull request on GitHub
```

## Useful Commands

```bash
# Clean build artifacts
dotnet clean

# Check project structure
dotnet sln list

# Run linting/code analysis
dotnet build /p:EnforceCodeStyleInBuild=true

# View project information
dotnet project-info
```

## Troubleshooting

**Build Fails with "The target framework 'net10.0' is not installed"**
- Install .NET 10.0 SDK from https://dotnet.microsoft.com/download

**Tests Not Finding Classes**
- Ensure test project references the main project in `.csproj`
- Rebuild the solution

## Resources

- [Microsoft .NET Documentation](https://docs.microsoft.com/dotnet)
- [Spectre.Console GitHub](https://github.com/spectreConsole/spectre.console)
- [C# Language Guide](https://docs.microsoft.com/en-us/dotnet/csharp/)
