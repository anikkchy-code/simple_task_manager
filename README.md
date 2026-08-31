# Simple Task Manager

A professional and clean Flutter application that demonstrates state management using the **Provider** package. The project follows a clean architecture by separating models, providers, and UI screens.

## Features

- **Add Tasks**: Enter a title and add new tasks to the list.
- **Toggle Completion**: Check/uncheck tasks with visual strikethrough feedback.
- **Delete Tasks**: Remove individual tasks instantly.
- **Empty State Handling**: Displays a clear "No Tasks Available" message when the list is empty.

## Architecture & File Structure

The project code is modularized into distinct files for better maintainability:

```text
lib/
├── main.dart             # App entry point & provider initialization
├── models/
│   └── task_model.dart   # Task data structure
├── providers/
│   └── task_provider.dart # Business logic and state management
└── screens/
    └── task_screen.dart  # User Interface (UI)
```

## State Management Practices

- Used `context.watch<TaskProvider>()` to listen and react to state changes in the UI.
- Used `context.read<TaskProvider>()` for calling provider methods dynamically without triggering unnecessary UI rebuilds.

## Getting Started

1. Clone the repository.
2. Run `flutter pub get` to install the **Provider** dependency.
3. Run `flutter run` on your preferred device.
