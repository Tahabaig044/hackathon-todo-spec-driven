# Todo Application

A console-based Todo application that allows users to manage their tasks through an interactive command-line interface. The application supports basic CRUD operations for todo items stored in memory.

## Features

- Add, view, update, delete, and mark tasks as complete/incomplete
- In-memory storage (no persistence)
- Command-line interface
- Task filtering by completion status

## Prerequisites

- Python 3.13+

## Installation

1. Clone or download the repository
2. Navigate to the project directory

## Usage

Run the application:

```bash
python src/main.py
```

## Available Commands

### Add a Task
```
add "title" ["description"]
```
Add a new task with a required title and optional description.

Example:
```
add "Buy groceries" "Milk, bread, eggs"
```

### List Tasks
```
list
```
List all tasks with their ID, title, description, and status.

### List Completed Tasks
```
list completed
```
List only completed tasks.

### List Pending Tasks
```
list pending
```
List only pending tasks.

### Update a Task
```
update <id> "new_title" ["new_description"]
```
Update the title and/or description of an existing task.

Example:
```
update 1 "Updated title" "Updated description"
```

### Mark Task as Complete
```
complete <id>
```
Mark a task as complete.

Example:
```
complete 1
```

### Mark Task as Incomplete
```
incomplete <id>
```
Mark a completed task as incomplete.

Example:
```
incomplete 1
```

### Delete a Task
```
delete <id>
```
Remove a task from the system.

Example:
```
delete 1
```

### Help
```
help
```
Show available commands and their usage.

### Quit
```
quit
```
Exit the application.

## Example Workflow

```
Welcome to the Todo Application!
Type 'help' for available commands.

> add "Complete project proposal" "Finish the project proposal document"
Task added with ID: 1

> add "Buy groceries"
Task added with ID: 2

> list
ID  Title                    Description                    Status
--  -----                    -----------                    ------
1   Complete project proposal  Finish the project proposal document  Pending
2   Buy groceries                                         Pending

> complete 1
Task 1 marked as complete

> list
ID  Title                    Description                    Status
--  -----                    -----------                    ------
1   Complete project proposal  Finish the project proposal document  Complete
2   Buy groceries                                         Pending

> list completed
ID  Title                    Description                    Status
--  -----                    -----------                    ------
1   Complete project proposal  Finish the project proposal document  Complete

> quit
Goodbye!
```

## Architecture

The application follows a clean architecture pattern:

- **CLI Layer**: Handles user input/output and command processing
- **Service Layer**: Contains business logic and validation
- **Data Layer**: Manages task data structure and in-memory storage