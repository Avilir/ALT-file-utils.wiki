# ALT-file-utils Wiki

Welcome to the ALT-file-utils documentation! This library provides robust file I/O utilities for Python with atomic writes, automatic retries, and comprehensive error handling.

## 🎯 Why ALT-file-utils?

File operations are fundamental to most applications, but they're often a source of bugs and data corruption. ALT-file-utils solves common file I/O problems:

- **Data Corruption**: Atomic writes ensure files are never left in a partially written state
- **Race Conditions**: Proper locking and atomic operations prevent conflicts
- **Transient Failures**: Automatic retry logic handles temporary network or disk issues
- **Error Handling**: Clear, specific exceptions make debugging easier
- **Cross-Platform**: Works reliably on Windows, macOS, and Linux

## 📚 Documentation Structure

### [API Reference](API-Reference)
Complete documentation of all functions, parameters, return values, and exceptions.

### [Usage Guide](Usage-Guide)
Step-by-step tutorials and examples for common tasks.

### [Use Cases](Use-Cases)
Real-world scenarios and solutions using ALT-file-utils.

### [Best Practices](Best-Practices)
Tips, patterns, and recommendations for effective usage.

## 🚀 Quick Start

### Installation

```bash
pip install ALT-file-utils
```

### Basic Example

```python
from alt_file_utils import atomic_write, safe_json_dump, safe_json_load

# Write a file atomically - no corruption even if interrupted
with atomic_write('important_data.txt') as f:
    f.write('This write is atomic!')

# Work with JSON safely
data = {'users': ['alice', 'bob'], 'count': 2}
safe_json_dump(data, 'config.json')

# Read with automatic error handling
loaded_data = safe_json_load('config.json')
```

## 🔧 Core Features

### 1. **Atomic Operations**
- `atomic_write` - Write files atomically using temporary files and rename
- Prevents corruption from crashes, power loss, or interruptions
- Works across all major operating systems

### 2. **Automatic Retries**
- `@retry_on_failure` decorator for handling transient failures
- Configurable retry count and delays
- Smart exception filtering

### 3. **Safe File Operations**
- `safe_file_read` / `safe_file_write` - Read and write with error handling
- `safe_copy` - Atomic file copying
- `safe_delete` - Safe deletion with missing_ok support
- `ensure_directory` - Create directories recursively

### 4. **Format Support**
- **JSON**: `safe_json_dump` / `safe_json_load`
- **YAML**: `safe_yaml_dump` / `safe_yaml_load`
- **TOML**: `safe_toml_load` (read-only)

### 5. **Utilities**
- `temporary_directory` - Context manager for temp directories
- `get_file_size` - Safe file size retrieval
- `is_file_locked` - Cross-platform lock detection

## 📊 Architecture

ALT-file-utils is designed with these principles:

1. **Safety First**: All operations prioritize data integrity
2. **Clear Errors**: Specific exceptions with helpful messages
3. **Cross-Platform**: Consistent behavior across operating systems
4. **Type Safe**: Full type hints for better IDE support
5. **Zero Dependencies**: Only PyYAML required, tomli optional

## 🔍 Common Use Cases

- **Configuration Management**: Safe reading/writing of config files
- **Data Persistence**: Reliable storage of application state
- **Log Rotation**: Atomic log file operations
- **Backup Systems**: Safe file copying and verification
- **Concurrent Applications**: Lock-aware file operations
- **CI/CD Pipelines**: Retry logic for network file systems

## 🤝 Contributing

We welcome contributions! Please see our [GitHub repository](https://github.com/Avilir/ALT-file-utils) for:
- Issue tracking
- Pull requests
- Development setup
- Contribution guidelines

## 📄 License

ALT-file-utils is released under the MIT License. See [LICENSE](https://github.com/Avilir/ALT-file-utils/blob/main/LICENSE) for details.

## 🔗 See Also

Other packages in the ALT series:
- [ALT-time-utils](https://pypi.org/project/ALT-time-utils/) - Time and date utilities
- [ALT-error-handling](https://pypi.org/project/ALT-error-handling/) - Advanced error handling

---

*Created and maintained by [Avi Layani](https://github.com/Avilir)*
