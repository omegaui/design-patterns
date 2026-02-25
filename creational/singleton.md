Ensures a class has only one instance and provides a global point of access to it.

Use sparingly — it's essentially a global variable.

```dart
class AppConfig {
  static final AppConfig _instance = AppConfig._();
  factory AppConfig() => _instance;
  AppConfig._();

  String apiUrl = 'https://api.example.com';
}

// Usage
final config = AppConfig(); // always returns the same instance
print(config.apiUrl);
```
