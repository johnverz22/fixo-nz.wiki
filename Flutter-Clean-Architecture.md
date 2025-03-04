# Introduction to Clean Architecture

Clean Architecture is a software design pattern that promotes separation of concerns by organizing code into distinct layers. This approach improves maintainability, testability, and scalability by ensuring that the core business logic remains independent of external frameworks and UI elements. By following Clean Architecture, developers can create modular and reusable components that simplify long-term development and facilitate easier updates or modifications.

## Why Use Clean Architecture?
1. **Separation of Concerns** - It divides the application into distinct layers, making it easier to manage and understand.
2. **Testability** - The independent nature of the layers allows for unit testing without dependencies on external systems.
3. **Scalability** - The modular structure makes it easier to add new features without affecting existing functionality.
4. **Maintainability** - Code is more organized and structured, reducing technical debt over time.
5. **Flexibility** - Business logic is independent of frameworks, allowing easy adaptation to new technologies or UI changes.

# Clean Architecture Structure

Each feature in Clean Architecture is separated into distinct layers:

![image](https://github.com/user-attachments/assets/1c4f8cb7-fe0c-4f25-a7f5-75aa5573073c)

## **Domain Layer (Brain of the System)**
The **Domain layer** is independent and contains business logic, rules, and data validation. It does not depend on any external elements, including Flutter. This layer makes decisions and ensures that data follows the rules defined within the application.

### **1. Entities (Knowledge/Rules)**
Entities define what the data should look like, representing properties and ensuring consistency. They act as the fundamental objects that can be returned by or sent to an API.

#### Example:
```dart
class Todo {
  final int id;
  final String title;
  final String description;
  final String category;
  final bool isDone;

  Todo({
    required this.id,
    required this.title,
    required this.description,
    required this.category,
    required this.isDone,
  });
}
```

### **2. Repositories (Memory Helper)**
Repositories define the contract for fetching and storing data but do not implement how data is retrieved.

#### Example:
```dart
abstract class TodoRepository {
  Future<void> addTodo(Todo todo);
  Future<List<Todo>> getTodos();
  Future<void> updateTodo(Todo todo);
  Future<void> deleteTodo(int id);
}
```

### **3. Use Cases (Decision/Action Logic)**
Use cases act as intermediaries between the UI and repositories, controlling how the app processes tasks.

#### Example:
```dart
class AddTodo {
  final TodoRepository repository;

  AddTodo(this.repository);

  Future<void> call(Todo todo) {
    return repository.addTodo(todo);
  }
}
```

---
## **Data Layer (Memory/Storage)**
The **Data layer** is responsible for retrieving, processing, and persisting data from local storage or an API.

### **1. Models**
Models define how data is structured, typically in JSON format or database tables. These are the data-layer equivalents of entities.

#### Example (Hive Model for Local Storage):
```dart
import 'package:hive/hive.dart';
part 'todo_model.g.dart';

@HiveType(typeId: 0)
class TodoModel extends HiveObject {
  @HiveField(0)
  int id;
  @HiveField(1)
  String title;
  @HiveField(2)
  String description;
  @HiveField(3)
  String category;
  @HiveField(4)
  bool isDone;

  TodoModel({
    required this.id,
    required this.title,
    required this.description,
    required this.category,
    required this.isDone,
  });
}
```

### **2. Repositories (Data Management)**
Repositories implement the domain repositories, managing data retrieval and persistence.

#### Example:
```dart
class TodoRepositoryImpl implements TodoRepository {
  final TodoLocalDataSource localDataSource;

  TodoRepositoryImpl(this.localDataSource);

  @override
  Future<void> addTodo(Todo todo) async {
    final todoModel = TodoModel(
      id: todo.id,
      title: todo.title,
      description: todo.description,
      category: todo.category,
      isDone: todo.isDone,
    );
    await localDataSource.addTodo(todoModel);
  }
}
```

### **3. Data Sources (Remote and Local)**
Data sources handle direct communication with APIs or databases.

#### Example (Local Storage using Hive):
```dart
abstract class TodoLocalDataSource {
  Future<void> addTodo(TodoModel todo);
  Future<List<TodoModel>> getTodos();
  Future<void> updateTodo(TodoModel todo);
  Future<void> deleteTodo(int id);
}

class TodoLocalDataSourceImpl implements TodoLocalDataSource {
  final Box<TodoModel> todoBox;

  TodoLocalDataSourceImpl(this.todoBox);

  @override
  Future<void> addTodo(TodoModel todo) async {
    await todoBox.put(todo.id, todo);
  }
}
```

---
## **Presentation Layer (App UI & Interaction)**
The **Presentation layer** consists of UI elements and state management. It handles user interactions and updates the UI accordingly.

### **1. Widgets**
Reusable UI components that display information or provide user interaction (e.g., buttons, text fields, cards).
#### Example(Custom Text Field Widget):
```dart
import 'package:flutter/material.dart';
  
class CustomTextField extends StatelessWidget {
  final TextEditingController controller;
  final String label;

  const CustomTextField({super.key, required this.controller, required this.label});

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.symmetric(vertical: 8.0),
      child: TextField(
        controller: controller,
        decoration: InputDecoration(labelText: label),
      ),
    );
  }
}

```

### **2. Screens**
Screens represent complete UI views, combining multiple widgets to create an interface (e.g., `home_screen.dart`, `profile_screen.dart`).
#### Example (Utilizing reusable widgets on a screen scaffold):

```dart
Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: const Text("Edit To-Do")),
      body: Padding(
        padding: const EdgeInsets.all(16.0),
        child: Column(
          children: [
            CustomTextField(controller: _titleController, label: "Title"),
            CustomTextField(controller: _descriptionController, label: "Description"),
            CustomTextField(controller: _categoryController, label: "Category"),
            CustomCheckbox(
              label: "Completed",
              value: _isDone,
              onChanged: (value) {
                setState(() {
                  _isDone = value;
                });
              },
            ),
            const SizedBox(height: 20),
            SaveButton(onPressed: _updateTodo),
          ],
        ),
      ),
    );
```


### **3. State Management**
State management handles UI updates based on user interactions or data changes.

#### Naming Conventions for State Management:
- **Provider** → `providers`
- **Riverpod** → `providers`
- **BLoC** → `bloc`
- **Cubit** → `cubit`
- **GetX** → `controllers` and `bindings`

---
## **Core (Shared Libraries & Utilities)**
The **Core layer** contains globally shared resources such as themes, routes, constants, and utilities.

---
## **Example Directory Structure**
```
/project_root
 ├── /features
 │   ├── /todo
 │   │   ├── /presentation
 │   │   │   ├── /screens  # HomeScreen, AddTodoScreen
 │   │   │   ├── /widgets  # TodoItem, InputField
 │   │   │   ├── /providers     # (or bloc, cubit, etc.)
 │   │   ├── /domain
 │   │   │   ├── /entities  # Todo
 │   │   │   ├── /repositories  # TodoRepository
 │   │   │   ├── /usecase  # AddTodo, DeleteTodo
 │   │   ├── /data
 │   │   │   ├── /models  # TodoModel
 │   │   │   ├── /repositories  # TodoRepositoryImpl
 │   │   │   ├── /datasources  # TodoLocalDataSource
 ├── /core  # Shared utilities, themes, configurations
 ├── /main.dart
```
---
This structured approach ensures a scalable, maintainable, and testable application, making development more efficient in the long run.
