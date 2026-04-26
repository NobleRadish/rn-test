# Task App - React Native Assignment

A simple task management mobile application built with React Native.

## Features

- **Task List Screen**: Display all tasks with their status (Done/Not Done)
- **Task Detail Screen**: View detailed information about a specific task
- **Add Task**: Create new tasks with title and description
- **Toggle Status**: Mark tasks as Done or Not Done
- **Delete Task**: Remove tasks from the list
- **Clean UI**: Simple and user-friendly interface

## Project Structure

```
rn-test/
├── App.tsx                          # Main app entry point
├── src/
│   ├── context/
│   │   └── TaskContext.tsx          # Task state management using Context API
│   ├── navigation/
│   │   └── AppNavigator.tsx         # Navigation configuration
│   ├── screens/
│   │   ├── TaskListScreen.tsx       # Main screen displaying task list
│   │   ├── TaskDetailScreen.tsx     # Task detail view
│   │   └── AddTaskScreen.tsx        # Add new task form
│   └── components/                  # Reusable components (if any)
├── android/                         # Android native code
├── ios/                             # iOS native code
└── package.json                     # Dependencies and scripts
```

## Tech Stack

- **React Native** 0.85.2
- **TypeScript** for type safety
- **React Navigation** 6.x for screen navigation
- **Context API** for state management
- **Functional Components** with hooks

## Prerequisites

Before running this project, make sure you have:

- **Node.js** (v16 or higher)
- **npm** or **yarn**
- **React Native development environment** set up
  - For iOS: Xcode (macOS only)
  - For Android: Android Studio with Android SDK

## How to Run

### 1. Install Dependencies

```bash
npm install
```

### 2. iOS Setup (macOS only)

```bash
cd ios
bundle install
bundle exec pod install
cd ..
```

### 3. Start Metro Bundler

```bash
npm start
```

### 4. Run on Device/Simulator

**For iOS:**
```bash
npm run ios
```

**For Android:**
```bash
npm run android
```

## Usage

1. **View Tasks**: The home screen displays all tasks with their current status
2. **Add Task**: Tap the floating "+" button to add a new task
3. **View Details**: Tap on any task to see its full details
4. **Toggle Status**: Tap the checkbox or use the toggle button in detail view
5. **Delete Task**: Tap the "Delete" button next to any task

## Architecture Decisions

- **Context API**: Used for global state management instead of Redux for simplicity
- **React Navigation**: Native stack navigator for smooth screen transitions
- **TypeScript**: Ensures type safety and better developer experience
- **Functional Components**: Modern React patterns with hooks

## Sample Data

The app comes with 2 sample tasks to demonstrate functionality:
- Sample Task 1 (Not Done)
- Sample Task 2 (Done)

## Notes

- All data is stored in memory (no persistence)
- The app supports both light and dark mode system themes
- Clean and minimal UI design focused on usability
