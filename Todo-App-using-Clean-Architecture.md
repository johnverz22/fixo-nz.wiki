
## Step 1: Setup the project

First, create a new Flutter project:

```bash
flutter create todo_clean_arch
cd todo_clean_arch
```

Now, add the necessary dependencies in your `pubspec.yaml`:

```yaml
dependencies:
  flutter:
    sdk: flutter
  flutter_riverpod: ^2.4.0
  riverpod_annotation: ^2.1.1
  freezed: ^2.4.1
  freezed_annotation: ^2.4.1
  dartz: ^0.10.1
  uuid: ^3.0.7
  shared_preferences: ^2.2.0

dev_dependencies:
  flutter_test:
    sdk: flutter
  build_runner: ^2.4.6
  riverpod_generator: ^2.2.3
  freezed: ^2.4.1
  json_serializable: ^6.7.1
```

Run `flutter pub get` to install the dependencies.

## Step 2: Create the folder structure

Let's set up a proper clean architecture folder structure:

```
lib/
├── core/
│   ├── errors/
│   ├── usecases/
│   └── utils/
├── data/
│   ├── datasources/
│   │   ├── local/
│   │   └── remote/
│   ├── models/
│   └── repositories/
├── domain/
│   ├── entities/
│   ├── repositories/
│   └── usecases/
├── presentation/
│   ├── pages/
│   ├── providers/
│   └── widgets/
└── main.dart
```

## Step 3: Define the core components

Let's create some base classes for our clean architecture.

Create `lib/core/errors/failures.dart`:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'failures.freezed.dart';

@freezed
class Failure with _$Failure {
  const factory Failure.serverFailure([String? message]) = ServerFailure;
  const factory Failure.cacheFailure([String? message]) = CacheFailure;
  const factory Failure.unexpectedFailure([String? message]) = UnexpectedFailure;
}
```

Create `lib/core/usecases/usecase.dart`:

```dart
import 'package:dartz/dartz.dart';
import '../errors/failures.dart';

abstract class UseCase<Type, Params> {
  Future<Either<Failure, Type>> call(Params params);
}

class NoParams {
  const NoParams();
}
```

## Step 4: Define the domain layer

Create the Todo entity in `lib/domain/entities/todo.dart`:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';

part 'todo.freezed.dart';

@freezed
class Todo with _$Todo {
  const factory Todo({
    required String id,
    required String title,
    required bool completed,
    String? description,
  }) = _Todo;
}
```

Define the repository interface in `lib/domain/repositories/todo_repository.dart`:

```dart
import 'package:dartz/dartz.dart';
import '../../core/errors/failures.dart';
import '../entities/todo.dart';

abstract class TodoRepository {
  Future<Either<Failure, List<Todo>>> getTodos();
  Future<Either<Failure, Todo>> getTodo(String id);
  Future<Either<Failure, Todo>> createTodo(Todo todo);
  Future<Either<Failure, Todo>> updateTodo(Todo todo);
  Future<Either<Failure, void>> deleteTodo(String id);
}
```

Create the use cases in `lib/domain/usecases/`:

1. `get_todos.dart`:

```dart
import 'package:dartz/dartz.dart';
import '../../core/errors/failures.dart';
import '../../core/usecases/usecase.dart';
import '../entities/todo.dart';
import '../repositories/todo_repository.dart';

class GetTodos implements UseCase<List<Todo>, NoParams> {
  final TodoRepository repository;

  GetTodos(this.repository);

  @override
  Future<Either<Failure, List<Todo>>> call(NoParams params) async {
    return await repository.getTodos();
  }
}
```

2. `create_todo.dart`:

```dart
import 'package:dartz/dartz.dart';
import '../../core/errors/failures.dart';
import '../../core/usecases/usecase.dart';
import '../entities/todo.dart';
import '../repositories/todo_repository.dart';

class CreateTodo implements UseCase<Todo, CreateTodoParams> {
  final TodoRepository repository;

  CreateTodo(this.repository);

  @override
  Future<Either<Failure, Todo>> call(CreateTodoParams params) async {
    return await repository.createTodo(params.todo);
  }
}

class CreateTodoParams {
  final Todo todo;

  CreateTodoParams(this.todo);
}
```

## Step 5: Implement the data layer

Create the Todo model in `lib/data/models/todo_model.dart`:

```dart
import 'package:freezed_annotation/freezed_annotation.dart';
import '../../domain/entities/todo.dart';

part 'todo_model.freezed.dart';
part 'todo_model.g.dart';

@freezed
class TodoModel with _$TodoModel {
  const TodoModel._();
  
  const factory TodoModel({
    required String id,
    required String title,
    required bool completed,
    String? description,
  }) = _TodoModel;

  factory TodoModel.fromJson(Map<String, dynamic> json) => _$TodoModelFromJson(json);
  
  factory TodoModel.fromEntity(Todo todo) {
    return TodoModel(
      id: todo.id,
      title: todo.title,
      completed: todo.completed,
      description: todo.description,
    );
  }
  
  Todo toEntity() {
    return Todo(
      id: id,
      title: title,
      completed: completed,
      description: description,
    );
  }
}
```

Create the local data source in `lib/data/datasources/local/todo_local_data_source.dart`:

```dart
import 'dart:convert';
import 'package:shared_preferences/shared_preferences.dart';
import '../../models/todo_model.dart';

abstract class TodoLocalDataSource {
  Future<List<TodoModel>> getTodos();
  Future<TodoModel> getTodo(String id);
  Future<TodoModel> saveTodo(TodoModel todo);
  Future<void> deleteTodo(String id);
}

class TodoLocalDataSourceImpl implements TodoLocalDataSource {
  final SharedPreferences sharedPreferences;
  final String _todosKey = 'todos';

  TodoLocalDataSourceImpl({required this.sharedPreferences});

  @override
  Future<List<TodoModel>> getTodos() async {
    final jsonString = sharedPreferences.getString(_todosKey);
    if (jsonString != null) {
      final List<dynamic> jsonList = json.decode(jsonString);
      return jsonList.map((item) => TodoModel.fromJson(item)).toList();
    }
    return [];
  }

  @override
  Future<TodoModel> getTodo(String id) async {
    final todos = await getTodos();
    final todo = todos.firstWhere(
      (todo) => todo.id == id,
      orElse: () => throw Exception('Todo not found'),
    );
    return todo;
  }

  @override
  Future<TodoModel> saveTodo(TodoModel todo) async {
    final todos = await getTodos();
    final todoIndex = todos.indexWhere((t) => t.id == todo.id);
    
    if (todoIndex >= 0) {
      todos[todoIndex] = todo;
    } else {
      todos.add(todo);
    }
    
    await sharedPreferences.setString(_todosKey, json.encode(todos.map((t) => t.toJson()).toList()));
    return todo;
  }

  @override
  Future<void> deleteTodo(String id) async {
    final todos = await getTodos();
    final filteredTodos = todos.where((todo) => todo.id != id).toList();
    await sharedPreferences.setString(_todosKey, json.encode(filteredTodos.map((t) => t.toJson()).toList()));
  }
}
```

Now implement the repository in `lib/data/repositories/todo_repository_impl.dart`:

```dart
import 'package:dartz/dartz.dart';
import '../../core/errors/failures.dart';
import '../../domain/entities/todo.dart';
import '../../domain/repositories/todo_repository.dart';
import '../datasources/local/todo_local_data_source.dart';
import '../models/todo_model.dart';

class TodoRepositoryImpl implements TodoRepository {
  final TodoLocalDataSource localDataSource;

  TodoRepositoryImpl({required this.localDataSource});

  @override
  Future<Either<Failure, List<Todo>>> getTodos() async {
    try {
      final todos = await localDataSource.getTodos();
      return Right(todos.map((model) => model.toEntity()).toList());
    } catch (e) {
      return Left(CacheFailure(e.toString()));
    }
  }

  @override
  Future<Either<Failure, Todo>> getTodo(String id) async {
    try {
      final todo = await localDataSource.getTodo(id);
      return Right(todo.toEntity());
    } catch (e) {
      return Left(CacheFailure(e.toString()));
    }
  }

  @override
  Future<Either<Failure, Todo>> createTodo(Todo todo) async {
    try {
      final todoModel = TodoModel.fromEntity(todo);
      final savedTodo = await localDataSource.saveTodo(todoModel);
      return Right(savedTodo.toEntity());
    } catch (e) {
      return Left(CacheFailure(e.toString()));
    }
  }

  @override
  Future<Either<Failure, Todo>> updateTodo(Todo todo) async {
    try {
      final todoModel = TodoModel.fromEntity(todo);
      final updatedTodo = await localDataSource.saveTodo(todoModel);
      return Right(updatedTodo.toEntity());
    } catch (e) {
      return Left(CacheFailure(e.toString()));
    }
  }

  @override
  Future<Either<Failure, void>> deleteTodo(String id) async {
    try {
      await localDataSource.deleteTodo(id);
      return const Right(null);
    } catch (e) {
      return Left(CacheFailure(e.toString()));
    }
  }
}
```

## Step 6: Set up Riverpod providers

Create `lib/presentation/providers/todo_providers.dart`:

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'package:todo_clean_arch/core/usecases/usecase.dart';
import 'package:todo_clean_arch/data/datasources/local/todo_local_data_source.dart';
import 'package:todo_clean_arch/data/repositories/todo_repository_impl.dart';
import 'package:todo_clean_arch/domain/entities/todo.dart';
import 'package:todo_clean_arch/domain/repositories/todo_repository.dart';
import 'package:todo_clean_arch/domain/usecases/create_todo.dart';
import 'package:todo_clean_arch/domain/usecases/get_todos.dart';
import 'package:uuid/uuid.dart';

// SharedPreferences provider
final sharedPreferencesProvider = Provider<SharedPreferences>((ref) {
  throw UnimplementedError('Should be overridden in main.dart');
});

// Data source provider
final todoLocalDataSourceProvider = Provider<TodoLocalDataSource>((ref) {
  final sharedPreferences = ref.watch(sharedPreferencesProvider);
  return TodoLocalDataSourceImpl(sharedPreferences: sharedPreferences);
});

// Repository provider
final todoRepositoryProvider = Provider<TodoRepository>((ref) {
  final localDataSource = ref.watch(todoLocalDataSourceProvider);
  return TodoRepositoryImpl(localDataSource: localDataSource);
});

// Use case providers
final getTodosProvider = Provider<GetTodos>((ref) {
  final repository = ref.watch(todoRepositoryProvider);
  return GetTodos(repository);
});

final createTodoProvider = Provider<CreateTodo>((ref) {
  final repository = ref.watch(todoRepositoryProvider);
  return CreateTodo(repository);
});

// State providers
final todoListProvider = StateNotifierProvider<TodoListNotifier, AsyncValue<List<Todo>>>((ref) {
  final getTodos = ref.watch(getTodosProvider);
  final createTodo = ref.watch(createTodoProvider);
  return TodoListNotifier(getTodos, createTodo);
});

class TodoListNotifier extends StateNotifier<AsyncValue<List<Todo>>> {
  final GetTodos _getTodos;
  final CreateTodo _createTodo;
  
  TodoListNotifier(this._getTodos, this._createTodo) : super(const AsyncValue.loading()) {
    loadTodos();
  }
  
  Future<void> loadTodos() async {
    state = const AsyncValue.loading();
    final result = await _getTodos(const NoParams());
    state = result.fold(
      (failure) => AsyncValue.error(failure, StackTrace.current),
      (todos) => AsyncValue.data(todos),
    );
  }
  
  Future<void> addTodo(String title, {String? description}) async {
    final newTodo = Todo(
      id: const Uuid().v4(),
      title: title,
      completed: false,
      description: description,
    );
    
    final result = await _createTodo(CreateTodoParams(newTodo));
    
    result.fold(
      (failure) {
        // Handle failure if needed
      },
      (todo) {
        state.whenData((todos) {
          state = AsyncValue.data([...todos, todo]);
        });
      },
    );
  }
  
  Future<void> toggleTodoStatus(Todo todo) async {
    final updatedTodo = todo.copyWith(completed: !todo.completed);
    final repository = await _createTodo(CreateTodoParams(updatedTodo));
    
    repository.fold(
      (failure) {
        // Handle failure if needed
      },
      (updated) {
        state.whenData((todos) {
          final index = todos.indexWhere((t) => t.id == updated.id);
          if (index != -1) {
            final newList = [...todos];
            newList[index] = updated;
            state = AsyncValue.data(newList);
          }
        });
      },
    );
  }
}

```

## Step 7: Create the UI

Create `lib/presentation/pages/home_page.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/todo_providers.dart';
import '../widgets/todo_list.dart';
import '../widgets/add_todo_form.dart';

class HomePage extends ConsumerWidget {
  const HomePage({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    return Scaffold(
      appBar: AppBar(
        title: const Text('Todo Clean Architecture'),
      ),
      body: Column(
        children: const [
          AddTodoForm(),
          Expanded(
            child: TodoList(),
          ),
        ],
      ),
    );
  }
}

```

Create `lib/presentation/widgets/todo_list.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/todo_providers.dart';

class TodoList extends ConsumerWidget {
  const TodoList({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context, WidgetRef ref) {
    final todosState = ref.watch(todoListProvider);
    
    return todosState.when(
      loading: () => const Center(child: CircularProgressIndicator()),
      error: (error, stack) => Center(child: Text('Error: $error')),
      data: (todos) {
        if (todos.isEmpty) {
          return const Center(child: Text('No todos yet. Add one!'));
        }
        
        return ListView.builder(
          itemCount: todos.length,
          itemBuilder: (context, index) {
            final todo = todos[index];
            return ListTile(
              title: Text(
                todo.title,
                style: TextStyle(
                  decoration: todo.completed ? TextDecoration.lineThrough : null,
                ),
              ),
              subtitle: todo.description != null ? Text(todo.description!) : null,
              leading: Checkbox(
                value: todo.completed,
                onChanged: (_) {
                  ref.read(todoListProvider.notifier).toggleTodoStatus(todo);
                },
              ),
            );
          },
        );
      },
    );
  }
}

```

Create `lib/presentation/widgets/add_todo_form.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import '../providers/todo_providers.dart';

class AddTodoForm extends ConsumerStatefulWidget {
  const AddTodoForm({Key? key}) : super(key: key);

  @override
  ConsumerState<AddTodoForm> createState() => _AddTodoFormState();
}

class _AddTodoFormState extends ConsumerState<AddTodoForm> {
  final _titleController = TextEditingController();
  final _descriptionController = TextEditingController();
  final _formKey = GlobalKey<FormState>();

  @override
  void dispose() {
    _titleController.dispose();
    _descriptionController.dispose();
    super.dispose();
  }

  void _submitForm() {
    if (_formKey.currentState!.validate()) {
      ref.read(todoListProvider.notifier).addTodo(
            _titleController.text,
            description: _descriptionController.text.isNotEmpty
                ? _descriptionController.text
                : null,
          );
      _titleController.clear();
      _descriptionController.clear();
      FocusScope.of(context).unfocus();
    }
  }

  @override
  Widget build(BuildContext context) {
    return Padding(
      padding: const EdgeInsets.all(16.0),
      child: Form(
        key: _formKey,
        child: Column(
          children: [
            TextFormField(
              controller: _titleController,
              decoration: const InputDecoration(
                labelText: 'Todo Title',
                border: OutlineInputBorder(),
              ),
              validator: (value) {
                if (value == null || value.isEmpty) {
                  return 'Please enter a title';
                }
                return null;
              },
            ),
            const SizedBox(height: 8),
            TextFormField(
              controller: _descriptionController,
              decoration: const InputDecoration(
                labelText: 'Description (optional)',
                border: OutlineInputBorder(),
              ),
              minLines: 2,
              maxLines: 3,
            ),
            const SizedBox(height: 16),
            ElevatedButton(
              onPressed: _submitForm,
              child: const Text('Add Todo'),
            ),
          ],
        ),
      ),
    );
  }
}

```

## Step 8: Update the main.dart file

Now update the `lib/main.dart` file:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:shared_preferences/shared_preferences.dart';
import 'presentation/pages/home_page.dart';
import 'presentation/providers/todo_providers.dart';

void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  final sharedPreferences = await SharedPreferences.getInstance();
  
  runApp(
    ProviderScope(
      overrides: [
        sharedPreferencesProvider.overrideWithValue(sharedPreferences),
      ],
      child: const MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  const MyApp({Key? key}) : super(key: key);

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Todo Clean Architecture',
      theme: ThemeData(
        primarySwatch: Colors.blue,
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}

```

## Step 9: Generate the necessary files

Run the following command to generate the required code:

```bash
flutter pub run build_runner build --delete-conflicting-outputs
```

This will generate all the necessary Freezed and JSON serialization files.

## Understanding Clean Architecture in Flutter

Let's break down what we've created and how it relates to clean architecture:

### 1. Domain Layer
- **Entities**: These are the core business objects (Todo)
- **Repositories (interfaces)**: Define the contract for data operations
- **Use Cases**: Represent the business logic/operations (GetTodos, CreateTodo)

### 2. Data Layer
- **Models**: Data representations of entities, with serialization logic
- **Data Sources**: Implementations that fetch/store data (local, remote)
- **Repository Implementations**: Concrete implementations of the domain repositories

### 3. Presentation Layer
- **Pages/Screens**: UI components
- **Providers**: State management with Riverpod
- **Widgets**: Reusable UI components

### Key Benefits of This Approach

1. **Separation of Concerns**: Each layer has its specific responsibility
2. **Testability**: Easier to test each component in isolation
3. **Maintainability**: Changes in one layer don't affect others
4. **Scalability**: Easy to add new features without disrupting existing code

### Riverpod's Role

Riverpod serves as the state management and dependency injection solution:

1. **Providers**: We defined providers for each layer (repository, use cases, etc.)
2. **StateNotifierProvider**: Manages the state of our todos
3. **Dependency Injection**: We injected dependencies through providers

## Next Steps

You could enhance this app by:

1. Adding more use cases (delete, update)
2. Implementing a remote data source with a REST API
3. Adding filtering and sorting capabilities
4. Implementing proper error handling UI
5. Creating detailed todo view screens