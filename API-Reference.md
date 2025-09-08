# API Reference

This page provides comprehensive documentation for all functions in ALT-file-utils.

## Table of Contents

- [Core Functions](#core-functions)
  - [atomic_write](#atomic_write)
  - [retry_on_failure](#retry_on_failure)
- [File Operations](#file-operations)
  - [safe_file_read](#safe_file_read)
  - [safe_file_write](#safe_file_write)
  - [safe_copy](#safe_copy)
  - [safe_delete](#safe_delete)
  - [ensure_directory](#ensure_directory)
- [Format-Specific Operations](#format-specific-operations)
  - [safe_json_dump](#safe_json_dump)
  - [safe_json_load](#safe_json_load)
  - [safe_yaml_dump](#safe_yaml_dump)
  - [safe_yaml_load](#safe_yaml_load)
  - [safe_toml_load](#safe_toml_load)
- [Utilities](#utilities)
  - [temporary_directory](#temporary_directory)
  - [get_file_size](#get_file_size)
  - [is_file_locked](#is_file_locked)
- [Exceptions](#exceptions)
- [Constants](#constants)

---

## Core Functions

### atomic_write

```python
@contextmanager
def atomic_write(
    filepath: Union[str, Path], 
    mode: str = "w", 
    encoding: Optional[str] = "utf-8"
) -> Generator[IO[Any], None, None]
```

Context manager for atomic file writes. Writes to a temporary file and atomically moves it to the target path only if the write succeeds.

**Parameters:**
- `filepath` (str | Path): Target file path
- `mode` (str): File open mode (default: 'w'). Supports text ('w', 'wt') and binary ('wb') modes
- `encoding` (str | None): File encoding for text mode (default: 'utf-8')

**Yields:**
- File handle for writing

**Raises:**
- `FileWriteError`: If the write operation fails

**Example:**
```python
# Text file
with atomic_write('data.txt') as f:
    f.write('Hello, World!')

# Binary file
with atomic_write('image.png', mode='wb') as f:
    f.write(binary_data)

# Custom encoding
with atomic_write('unicode.txt', encoding='utf-16') as f:
    f.write('Unicode text: 你好')
```

**How it works:**
1. Creates a temporary file in the same directory as the target
2. Writes data to the temporary file
3. On successful completion, atomically renames temp file to target
4. On failure, cleans up the temporary file
5. Ensures parent directories exist

---

### retry_on_failure

```python
def retry_on_failure(
    max_attempts: int = 3,
    delay: float = 1.0,
    exceptions: Tuple[Type[Exception], ...] = (IOError, OSError, FileNotFoundError)
) -> Callable[[F], F]
```

Decorator that retries a function on specific failures.

**Parameters:**
- `max_attempts` (int): Maximum number of attempts (default: 3)
- `delay` (float): Delay between attempts in seconds (default: 1.0)
- `exceptions` (tuple): Exception types to retry on (default: IOError, OSError, FileNotFoundError)

**Returns:**
- Decorated function that implements retry logic

**Example:**
```python
@retry_on_failure(max_attempts=5, delay=0.5)
def flaky_network_read():
    return read_from_network_drive()

# Custom exceptions
@retry_on_failure(exceptions=(ConnectionError, TimeoutError))
def api_call():
    return fetch_data()
```

---

## File Operations

### safe_file_read

```python
def safe_file_read(
    filepath: Union[str, Path], 
    mode: str = "r", 
    encoding: str = "utf-8"
) -> str
```

Safely read content from a file with error handling.

**Parameters:**
- `filepath` (str | Path): Path to file to read
- `mode` (str): Read mode (default: 'r')
- `encoding` (str): File encoding (default: 'utf-8')

**Returns:**
- str: File content

**Raises:**
- `FileReadError`: If file doesn't exist or read fails

**Example:**
```python
# Read text file
content = safe_file_read('config.txt')

# Read with specific encoding
content = safe_file_read('data.csv', encoding='latin-1')
```

---

### safe_file_write

```python
def safe_file_write(
    content: Union[str, bytes],
    filepath: Union[str, Path],
    mode: str = "w",
    encoding: str = "utf-8"
) -> None
```

Safely write content to a file with atomic write and error handling.

**Parameters:**
- `content` (str | bytes): Content to write
- `filepath` (str | Path): Target file path
- `mode` (str): Write mode (default: 'w')
- `encoding` (str): File encoding for text mode (default: 'utf-8')

**Raises:**
- `FileWriteError`: If the write fails
- `TypeError`: If content type doesn't match mode

**Example:**
```python
# Write text
safe_file_write('Hello, World!', 'output.txt')

# Write binary
safe_file_write(b'\x00\x01\x02', 'data.bin', mode='wb')
```

---

### safe_copy

```python
def safe_copy(
    source: Union[str, Path],
    destination: Union[str, Path],
    overwrite: bool = True
) -> None
```

Safely copy a file using atomic write to prevent corruption.

**Parameters:**
- `source` (str | Path): Source file path
- `destination` (str | Path): Destination file path
- `overwrite` (bool): Whether to overwrite existing file (default: True)

**Raises:**
- `FileReadError`: If source file doesn't exist
- `FileOperationError`: If destination exists and overwrite=False
- `FileWriteError`: If copy fails

**Example:**
```python
# Simple copy
safe_copy('original.txt', 'backup.txt')

# Prevent overwrite
safe_copy('source.txt', 'dest.txt', overwrite=False)

# Copy to different directory
safe_copy('data.csv', 'backups/data_backup.csv')
```

---

### safe_delete

```python
def safe_delete(
    filepath: Union[str, Path],
    missing_ok: bool = True
) -> None
```

Safely delete a file with proper error handling.

**Parameters:**
- `filepath` (str | Path): File to delete
- `missing_ok` (bool): If True, don't raise error if file doesn't exist (default: True)

**Raises:**
- `FileOperationError`: If delete fails or file doesn't exist when missing_ok=False

**Example:**
```python
# Delete if exists
safe_delete('temp.txt')

# Require file to exist
safe_delete('important.txt', missing_ok=False)
```

---

### ensure_directory

```python
def ensure_directory(path: Union[str, Path]) -> Path
```

Ensure a directory exists, creating it and parent directories if necessary.

**Parameters:**
- `path` (str | Path): Directory path to create

**Returns:**
- Path: The directory path as a Path object

**Raises:**
- `FileOperationError`: If directory creation fails

**Example:**
```python
# Create single directory
ensure_directory('logs')

# Create nested directories
ensure_directory('data/processed/2024')

# Returns Path object
log_dir = ensure_directory('logs')
log_file = log_dir / 'app.log'
```

---

## Format-Specific Operations

### safe_json_dump

```python
def safe_json_dump(
    data: Dict[str, Any],
    filepath: Union[str, Path],
    indent: int = 2,
    **kwargs: Any
) -> None
```

Safely write JSON data to a file with atomic write.

**Parameters:**
- `data` (dict): Data to serialize to JSON
- `filepath` (str | Path): Target file path
- `indent` (int): JSON indentation (default: 2)
- `**kwargs`: Additional arguments passed to json.dump()

**Raises:**
- `FileParseError`: If data cannot be serialized to JSON
- `FileWriteError`: If write fails

**Example:**
```python
# Basic usage
data = {'name': 'John', 'age': 30}
safe_json_dump(data, 'person.json')

# Custom formatting
safe_json_dump(data, 'compact.json', indent=None)

# Additional options
safe_json_dump(data, 'sorted.json', sort_keys=True, ensure_ascii=False)
```

---

### safe_json_load

```python
def safe_json_load(filepath: Union[str, Path]) -> Dict[str, Any]
```

Safely load JSON data from a file with error handling.

**Parameters:**
- `filepath` (str | Path): Path to JSON file

**Returns:**
- dict: Parsed JSON data

**Raises:**
- `FileReadError`: If file doesn't exist or cannot be read
- `FileParseError`: If file contains invalid JSON

**Example:**
```python
# Load JSON data
config = safe_json_load('config.json')

# Handle errors
try:
    data = safe_json_load('data.json')
except FileParseError:
    print("Invalid JSON format")
except FileReadError:
    print("File not found")
```

---

### safe_yaml_dump

```python
def safe_yaml_dump(
    data: Dict[str, Any],
    filepath: Union[str, Path],
    **kwargs: Any
) -> None
```

Safely write YAML data to a file with atomic write.

**Parameters:**
- `data` (dict): Data to serialize to YAML
- `filepath` (str | Path): Target file path
- `**kwargs`: Additional arguments passed to yaml.dump()

**Raises:**
- `FileParseError`: If data cannot be serialized to YAML
- `FileWriteError`: If write fails

**Example:**
```python
# Basic usage
config = {
    'database': {
        'host': 'localhost',
        'port': 5432
    }
}
safe_yaml_dump(config, 'config.yml')

# Custom options
safe_yaml_dump(config, 'config.yaml', default_style='"')
```

---

### safe_yaml_load

```python
def safe_yaml_load(filepath: Union[str, Path]) -> Dict[str, Any]
```

Safely load YAML data from a file with error handling.

**Parameters:**
- `filepath` (str | Path): Path to YAML file

**Returns:**
- dict: Parsed YAML data

**Raises:**
- `FileReadError`: If file doesn't exist or cannot be read
- `FileParseError`: If file contains invalid YAML

**Example:**
```python
# Load YAML configuration
config = safe_yaml_load('settings.yml')

# Load from Path object
from pathlib import Path
config_path = Path('config') / 'app.yaml'
settings = safe_yaml_load(config_path)
```

---

### safe_toml_load

```python
def safe_toml_load(filepath: Union[str, Path]) -> Dict[str, Any]
```

Safely load TOML data from a file with error handling. Requires Python 3.11+ or tomli package.

**Parameters:**
- `filepath` (str | Path): Path to TOML file

**Returns:**
- dict: Parsed TOML data

**Raises:**
- `RuntimeError`: If TOML support is not available
- `FileReadError`: If file doesn't exist or cannot be read
- `FileParseError`: If file contains invalid TOML

**Example:**
```python
# Load pyproject.toml
project_config = safe_toml_load('pyproject.toml')

# Access nested data
dependencies = project_config['project']['dependencies']
```

---

## Utilities

### temporary_directory

```python
@contextmanager
def temporary_directory(
    prefix: Optional[str] = None,
    suffix: Optional[str] = None,
    dir: Optional[Union[str, Path]] = None
) -> Generator[Path, None, None]
```

Context manager that creates a temporary directory and cleans it up.

**Parameters:**
- `prefix` (str | None): Directory name prefix
- `suffix` (str | None): Directory name suffix
- `dir` (str | Path | None): Parent directory for temp dir

**Yields:**
- Path: Path to the temporary directory

**Example:**
```python
# Basic usage
with temporary_directory() as temp_dir:
    temp_file = temp_dir / 'data.txt'
    temp_file.write_text('temporary data')
    # Directory and contents are deleted on exit

# Custom prefix
with temporary_directory(prefix='test_') as temp_dir:
    run_tests_in(temp_dir)

# Specific location
with temporary_directory(dir='/var/tmp') as temp_dir:
    process_large_files(temp_dir)
```

---

### get_file_size

```python
def get_file_size(filepath: Union[str, Path]) -> int
```

Get the size of a file in bytes.

**Parameters:**
- `filepath` (str | Path): Path to file

**Returns:**
- int: File size in bytes

**Raises:**
- `FileReadError`: If file doesn't exist or size cannot be determined

**Example:**
```python
# Get file size
size = get_file_size('video.mp4')
print(f"File size: {size:,} bytes")

# Human-readable size
size = get_file_size('document.pdf')
size_mb = size / (1024 * 1024)
print(f"Size: {size_mb:.2f} MB")
```

---

### is_file_locked

```python
def is_file_locked(filepath: Union[str, Path]) -> bool
```

Check if a file is locked (platform-agnostic).

**Parameters:**
- `filepath` (str | Path): Path to file to check

**Returns:**
- bool: True if file appears to be locked, False otherwise

**Example:**
```python
# Check before processing
if is_file_locked('database.db'):
    print("Database is in use, waiting...")
    time.sleep(1)

# Use in retry logic
while is_file_locked('output.xlsx'):
    print("Excel file is open, please close it")
    time.sleep(5)
```

**Note:** Lock detection is best-effort and may not be 100% accurate on all platforms.

---

## Exceptions

ALT-file-utils provides a hierarchy of specific exceptions:

### FileUtilsError
Base exception for all file utilities errors.

### FileOperationError
Base exception for file operation failures. Subclasses:

- **FileReadError**: Raised when file reading fails
- **FileWriteError**: Raised when file writing fails
- **FileParseError**: Raised when file parsing fails (JSON/YAML/TOML)
- **FileLockError**: Raised when file locking operations fail

**Example:**
```python
from alt_file_utils import (
    FileReadError, 
    FileWriteError, 
    FileParseError,
    safe_json_load
)

try:
    data = safe_json_load('config.json')
except FileReadError as e:
    print(f"Could not read file: {e}")
except FileParseError as e:
    print(f"Invalid JSON format: {e}")
```

---

## Constants

### Configuration Constants

```python
DEFAULT_ENCODING = "utf-8"          # Default text encoding
MAX_RETRY_ATTEMPTS = 3              # Default retry attempts
RETRY_DELAY_SECONDS = 1.0           # Default retry delay
JSON_INDENT_SPACES = 2              # Default JSON indentation
TEMP_FILE_PREFIX = "."              # Prefix for temporary files
TEMP_FILE_SUFFIX = ".tmp"           # Suffix for temporary files
```

### Package Information

```python
PACKAGE_NAME = "alt_file_utils"     # Package name
PACKAGE_VERSION = "0.1.0"           # Current version
```

**Example:**
```python
from alt_file_utils import PACKAGE_VERSION, DEFAULT_ENCODING

print(f"Using ALT-file-utils v{PACKAGE_VERSION}")
print(f"Default encoding: {DEFAULT_ENCODING}")
```
